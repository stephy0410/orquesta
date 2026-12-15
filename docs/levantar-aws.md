# Apagar y volver a levantar la demo en AWS (cuenta propia)

Guía para hacer `terraform destroy` sin perder nada importante y, más adelante, volver a levantar la demo. El `terraform apply` tarda unos **20–30 min** (lo más lento son RDS y CloudFront). Con los pasos manuales, cuenta con **~1 h** en total.

> **Ojo:** cada `apply` crea un dominio de CloudFront **nuevo** (`dXXXX.cloudfront.net`), así que los links viejos dejan de servir. Los datos de la base también se pierden (`skip_final_snapshot = true` en el perfil `lab`).

Datos fijos de esta demo:

| Qué | Valor |
| --- | --- |
| Perfil de AWS CLI | `orquesta-deploy` (usuario IAM, `us-east-1`) |
| Workspace de Terraform | `personal` |
| Variables | `terraform/personal.tfvars` (ignorado por git; **no lo borres**) |
| Llave de Stripe | `back/.env` → `STRIPE_SECRET` (ignorado por git; **no lo borres**) |

---

## 1. Antes del destroy

1. **Confirma que tienes la llave de Stripe en `back/.env`** (`STRIPE_SECRET=sk_test_…`). El secreto de AWS se borra al instante (`recovery_window_in_days = 0`), así que esa copia local es la única que queda.
2. **Respalda `terraform/personal.tfvars`** (por ejemplo, en un gestor de contraseñas o en una nota privada). Si se pierde, abajo está su contenido.
3. **Guarda evidencia de la demo funcionando**: capturas o un video corto. Es lo que verán los reclutadores mientras la demo está apagada.
4. Quita o actualiza el link de la demo en el README, el CV y LinkedIn.

## 2. Destroy

```bash
cd terraform
export AWS_PROFILE=orquesta-deploy
terraform workspace select personal
terraform destroy -var-file=personal.tfvars     # ~15–20 min; CloudFront es lo más lento
```

Limpieza de lo que **no** creó Terraform:

```bash
# Dashboard creado a mano con la CLI para la prueba de carga
aws cloudwatch delete-dashboards --dashboard-names Orquesta-escalabilidad

# Comprobar que no quedó nada de Orquesta
aws rds describe-db-instances --query 'DBInstances[].DBInstanceIdentifier'
aws lambda list-functions --query 'Functions[?starts_with(FunctionName,`orquesta`)].FunctionName'
aws cloudfront list-distributions --query 'DistributionList.Items[].DomainName'
aws cloudwatch describe-alarms --query 'MetricAlarms[].AlarmName'
```

La llave KMS queda "pendiente de borrado" 7 días; eso no cobra. **No toques** los recursos de otros proyectos de la misma cuenta (p. ej. Lightsail).

---

## 3. Volver a levantar

### 3.1 Requisitos

- Terraform ≥ 1.5, AWS CLI v2 con el perfil `orquesta-deploy`, Node ≥ 20.
- `terraform/personal.tfvars` con este contenido (cambia el correo por el tuyo):

```hcl
environment                  = "lab"
use_lab_role                 = false
enable_cloudfront            = true
enable_waf                   = false   # estaba en true; cuesta ~USD 7.5/mes y no hace falta para la demo
email_provider_mode          = "ses"
ses_sender_email             = "<tu-correo>"
sms_provider_mode            = "capture" # el plan gratuito no permite SMS
sqs_consumer_max_concurrency = 2
db_backup_retention_days     = 1         # máximo del plan gratuito
alarm_email                  = "<tu-correo>"
```

### 3.2 Compilar front y back

Terraform sube lo que encuentra en `front/dist/orquesta/browser` y empaqueta la carpeta `back/` **con su `node_modules`**, así que ambos deben estar listos:

```bash
git checkout main && git pull
cd front && npm ci && npm run build && cd ..
cd back  && npm ci && cd ..
```

No hace falta tocar `front/public/runtime-config.js`: Terraform sube su propia versión. Si lo cambiaste en local para apuntar a `localhost`, no lo subas.

### 3.3 Apply

```bash
cd terraform
export AWS_PROFILE=orquesta-deploy
# Sin esto los pagos usan el PSP simulado:
export TF_VAR_stripe_secret_key="$(grep '^STRIPE_SECRET=' ../back/.env | cut -d= -f2-)"

terraform init
terraform workspace select personal
terraform plan  -var-file=personal.tfvars -out=tfplan
terraform apply tfplan                              # ~20–30 min
terraform output frontend_url                       # el link nuevo de la demo
```

**Cualquier `apply` posterior debe llevar `TF_VAR_stripe_secret_key`**; si no, reemplaza el secreto con la llave vacía y Stripe deja de funcionar.

### 3.4 Pasos manuales después del apply

1. **Verificar el remitente de SES:** llega un correo de AWS a `ses_sender_email`; haz clic en el link. Sin esto no sale ningún correo (registro, invitaciones).
2. **Confirmar la suscripción de alarmas:** llega otro correo de SNS a `alarm_email` ("AWS Notification – Subscription Confirmation").
3. **SES sigue en sandbox:** solo se envía a correos verificados. Para cada correo de prueba:
   ```bash
   aws sesv2 create-email-identity --email-identity <correo-de-prueba>
   ```
   Para invitados de mentira usa `success+cualquiercosa@simulator.amazonses.com` (no necesita verificación).
4. **Comprobar que responde:**
   ```bash
   curl "$(terraform output -raw api_endpoint)/health"   # CloudFront solo enruta /v1/* al API
   ```
   La primera llamada aplica las migraciones (`AUTO_MIGRATE=true`) y puede tardar unos segundos.
5. **Crear los datos de demo a mano** desde la UI: un planner con correo verificado, un evento con invitados, mesas, un proveedor y algún pago de prueba con Stripe (`4242 4242 4242 4242`). `npm run seed` **no funciona** contra AWS porque lee los códigos de verificación de `/__dev/messages`, que solo existe en local.
6. **Actualizar el link nuevo** en el README, el CV y LinkedIn.

### 3.5 Para que no cobre de más

- La regla `orquesta-lab-maintenance-sweep` arranca **activa** (corre cada minuto). Si detienes la RDS, desactiva también la regla; si no, el poller falla cada minuto y llegan correos de alarma:
  ```bash
  aws rds stop-db-instance --db-instance-identifier <id-de-la-rds>
  aws events disable-rule --name orquesta-lab-maintenance-sweep
  ```
  Una RDS detenida se vuelve a encender sola a los 7 días.
- Se crean 19 alarmas de CloudWatch; la capa gratuita cubre 10 (las demás cuestan ~USD 0.10 c/u al mes).
- Costo aproximado prendida sin WAF: **~USD 16–17/mes** (RDS ~12.5, IPs públicas ~3.5, KMS/Secrets ~1.3, alarmas ~0.9).
- La cuota de concurrencia de Lambda (1000) es de la cuenta y se conserva; la Lambda `api` queda topada a 30 por la RDS micro.
