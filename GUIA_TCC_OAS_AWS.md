# Guia TCC: K3s de 3 nodos en AWS

Esta guia esta preparada para reutilizarse en otros laboratorios de AWS.
Reemplaza cada valor entre `< >` por los valores reales de la cuenta y region
que estes usando. No incluyas contrasenas ni claves temporales en el documento
entregado.

## Arquitectura final

Esta guía utiliza la configuración probada anteriormente:

| Componente | Dónde vive |
|---|---|
| Kubernetes K3s | 3 EC2: 1 master y 2 workers |
| MongoDB 8.0 | EC2 separada con IP publica |
| SQL Server Express | Amazon RDS con acceso publico |
| Frontend React | Amazon S3 |
| Backend Java 8.0 | Pod Kubernetes en worker backend 1 |
| Backend Python 8.0 | Pod Kubernetes en worker backend 2 |
| Imágenes Docker | Amazon ECR |
| VPC, subredes y Security Groups | Infraestructura, no cuentan como servicios |

Los repositorios Docker deben recibir nombres propios para cada laboratorio.
En esta guía se utilizan los nombres:

```text
<ECR_REGISTRY>/evi-backend1:8.0
<ECR_REGISTRY>/evi-backend2:8.0
```

`<ECR_REGISTRY>` se obtiene desde AWS ECR y tiene el formato:

```text
<AWS_ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com
```

Para el video TCC, los cuatro recursos AWS demostrables recomendados son:

1. Amazon EC2.
2. Amazon RDS for SQL Server.
3. Amazon S3.
4. Amazon ECR.

El frontend debe quedar desplegado en S3. Las imágenes Java y Python se pueden
guardar en Docker Hub o ECR. Para contar cuatro servicios AWS sin discusiones,
usa EC2, RDS, S3 y ECR. MongoDB se ejecuta dentro del cómputo EC2.

---

## 1. Preparación en Windows

Instalar o tener disponibles:

- Docker Desktop abierto.
- Docker Buildx.
- Git.
- MobaXterm.
- Azure Data Studio o SSMS.
- Navegador para AWS Console.

Comprobar Docker:

```powershell
docker version
docker buildx version
```

Comprobar Git:

```powershell
git --version
```

Registra en una hoja los siguientes valores antes de comenzar:

```text
AWS_ACCOUNT_ID=
AWS_REGION=
RDS_ENDPOINT=
RDS_USERNAME=
RDS_PASSWORD=
MONGO_PUBLIC_IP=
MONGO_PASSWORD=
JAVA_PUBLIC_IP=
PYTHON_PUBLIC_IP=
FRONTEND_BUCKET_NAME=
ECR_REGISTRY=
S3_FRONTEND_URL=
```

No escribas las contraseñas reales en comandos mostrados a terceros.
Configura AWS CLI solo si vas a usar ECR.

---

## 2. Clonar los repositorios

```powershell
cd C:\Users\TU_USUARIO\Desktop

git clone https://github.com/vallegrande/ASE251S4_T03-be.git
git clone https://github.com/vallegrande/ASE251S4_T03_ba.git
git clone -b develop https://github.com/vallegrande/ASE251S4_T03-fe.git
```

Verificar que existen los Dockerfiles:

```text
ASE251S4_T03-be\dockerfile-piero\Dockerfile
ASE251S4_T03_ba\Dockerfile
```

---

## 3. Construir las dos imágenes backend versión 8.0

Los builds deben ser de arquitectura `linux/amd64`, aunque la PC sea Windows o ARM.

### Backend Java

```powershell
cd C:\Users\TU_USUARIO\Desktop\ASE251S4_T03-be

docker buildx build --platform linux/amd64 `
  -t evi-backend1:8.0 `
  --load .
```

Si tu Dockerfile personalizado está dentro de `dockerfile-piero`, usa:

```powershell
docker buildx build --platform linux/amd64 `
  -f dockerfile-piero/Dockerfile `
  -t evi-backend1:8.0 `
  --load .
```

### Backend Python

```powershell
cd C:\Users\TU_USUARIO\Desktop\ASE251S4_T03_ba

docker buildx build --platform linux/amd64 `
  -t evi-backend2:8.0 `
  --load .
```

### Amazon ECR para las imágenes backend

Amazon ECR permite demostrar el almacenamiento de imágenes como uno de los
cuatro servicios AWS: EC2, RDS, S3 y ECR. MongoDB sigue ejecutándose dentro de
EC2 y no reemplaza ninguno de esos cuatro recursos demostrables.

El frontend no se almacena en ECR: se publica directamente en S3. Docker Hub
puede utilizarse como alternativa, pero no cuenta como servicio AWS.

#### 3.1. Crear los repositorios privados

En AWS Console:

1. Abre **Amazon ECR**.
2. Selecciona **Private** en el tipo de repositorio.
3. Pulsa **Create repository**.
4. Configura el primer repositorio:
   - **Visibility settings:** `Private`.
   - **Repository name:** `evi-backend1`.
   - **Tag immutability:** `Mutable`, si deseas reemplazar la etiqueta `8.0`.
   - **Encryption:** conserva `AES-256`.
   - **Scan on push:** puede activarse como opción adicional.
   - **KMS encryption:** no es necesario para el laboratorio.
5. Pulsa **Create repository**.
6. AWS mostrará el URI del repositorio. Tendrá una forma similar:

```text
123456789012.dkr.ecr.us-east-1.amazonaws.com/evi-backend1
```

7. Repite los pasos desde **Create repository** para crear el segundo:

```text
evi-backend2
```

8. Conserva la configuración privada y AES-256. El URI esperado será:

```text
123456789012.dkr.ecr.us-east-1.amazonaws.com/evi-backend2
```

Reemplaza `123456789012` por el ID real de tu cuenta AWS. Ambos
repositorios deben crear cada uno en la región utilizada por las EC2,
preferentemente `us-east-1`.

Los repositorios ECR funcionan como almacenamiento privado de las imágenes
Docker. El repositorio `evi-backend1` almacenará la imagen Spring Boot y el
repositorio `evi-backend2` almacenará la imagen FastAPI. Después del primer
`docker push`, cada repositorio mostrará la etiqueta `8.0`, el tamaño, el
digest y la fecha de publicación.

#### 3.2. Preparar AWS CLI

ECR necesita AWS CLI para generar el login temporal.

Instala AWS CLI desde la página oficial de AWS y verifica:

```powershell
aws --version
aws sts get-caller-identity
```

En AWS Academy, usa las credenciales temporales entregadas por el laboratorio:

```powershell
aws configure
```

Completa:

```text
AWS Access Key ID: clave temporal
AWS Secret Access Key: clave secreta temporal
AWS Session Token: token temporal
Default region name: us-east-1
Default output format: json
```

No publiques ni subas las claves temporales a Git o Docker Hub.

#### 3.3. Autenticarse en ECR

Desde PowerShell:

```powershell
aws ecr get-login-password --region us-east-1 |
docker login --username AWS --password-stdin
123456789012.dkr.ecr.us-east-1.amazonaws.com
```

Usa el inicio de Docker con el argumento `--password-stdin` separado por
líneas solamente si mantienes cada comando escrito exactamente y sin saltos
incorrectos. El formato recomendado es una sola línea:

```powershell
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
```

El login temporal normalmente expira después de 12 horas.

#### 3.4. Construir y subir Backend Java

Desde `ASE251S4_T03-be`:

```powershell
docker buildx build --platform linux/amd64 `
  -f dockerfile-piero/Dockerfile `
  -t evi-backend1:8.0 `
  .

docker tag evi-backend1:8.0 `
  123456789012.dkr.ecr.us-east-1.amazonaws.com/evi-backend1:8.0

docker push `
  123456789012.dkr.ecr.us-east-1.amazonaws.com/evi-backend1:8.0
```

#### 3.5. Construir y subir Backend Python

Desde `ASE251S4_T03_ba`:

```powershell
docker buildx build --platform linux/amd64 `
  -t evi-backend2:8.0 `
  .

docker tag evi-backend2:8.0 `
  123456789012.dkr.ecr.us-east-1.amazonaws.com/evi-backend2:8.0

docker push `
  123456789012.dkr.ecr.us-east-1.amazonaws.com/evi-backend2:8.0
```

Si el repositorio ya contenía una imagen con la etiqueta `8.0`, AWS podrá
mostrar la versión reemplazada cuando el repositorio esté configurado con
tags mutables. Para evitar confusión en la presentación, se recomienda crear
también las etiquetas `8.1`, `8.2`, etc.

#### 3.6. Usar las imágenes desde K3s

Sustituye en los manifiestos las imágenes Docker Hub:

```yaml
image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/evi-backend1:8.0
```

```yaml
image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/evi-backend2:8.0
```

Los nodos EC2 necesitan permiso para descargar desde ECR. Si no tienen el
permisos permitido por AWS Academy, mantén temporalmente Docker Hub. Para
usar ECR sin copiar credenciales al manifiesto, asigna a las EC2 un IAM Role
que incluya `AmazonEC2ContainerRegistryPullOnly` o una política equivalente.

El namespace no necesita una imagen pull secret cuando el nodo obtiene permisos
mediante su Instance Profile.

Desde el master:

```bash
cd ~/manifest-piero

sudo kubectl apply -f .
sudo kubectl rollout restart deployment \
  -n piero-sotelo-23-namespace

sudo kubectl get pods \
  -n piero-sotelo-23-namespace \
  -o wide
```

Verifica en AWS Console:

- Repositorio `evi-backend1` con una imagen `8.0`.
- Repositorio `evi-backend2` con una imagen `8.0`.
- Estado de la imagen, tamaño y fecha de publicación.

Verifica en el master:

```bash
sudo kubectl describe pod POD_BACKEND1 \
  -n piero-sotelo-23-namespace |
  grep -i image

sudo kubectl describe pod POD_BACKEND2 \
  -n piero-sotelo-23-namespace |
  grep -i image
```

### Frontend React

El frontend no debe convertirse en una imagen Docker para esta arquitectura:
se genera con Vite y se publica directamente en S3. Mantén el código, pero no
lances el contenedor `evi-frontend` dentro de Kubernetes.

Las imágenes locales deben comprobarse con:

```powershell
docker images evi-backend1
docker images evi-backend2
```

---

## 4. Crear Amazon RDS SQL Server

En AWS Console:

1. Abra RDS.
2. Seleccione **Create database**.
3. Seleccione **Standard create**.
4. Motor: **Microsoft SQL Server**.
5. Edición: **Express**.
6. Plantilla: **Dev/Test** o **Free tier** si está disponible.
7. Clase: `db.t3.micro` o la más pequeña disponible.
8. Database identifier: un nombre propio, por ejemplo `losqueensagro-sql`.
9. Master username: `admin`.
10. Master password: la que usarás en Kubernetes.
11. Public access: **Yes**.
12. VPC: la VPC default.
13. Inicial database name: `losqueens_db`.
14. Desactive automated backups para la sesión de laboratorio si la consola lo permite.
15. Desactive storage autoscaling para evitar aumentos de costo.

Anote:

```text
RDS ENDPOINT:
RDS USERNAME: admin
RDS PASSWORD:
RDS DATABASE: losqueens_db
RDS PORT: 1433
```

La contraseña debe coincidir exactamente con el Secret de Kubernetes.

RDS debe mostrar un endpoint DNS publico y el recurso debe estar asociado
a `evi-rds-sg`.

---

## 5. Crear los Security Groups

Crear el Security Group `evi-ec2-sg`.

| Tipo | Protocolo | Puerto | Origen | Uso |
|---|---|---|---:|---|
| SSH | TCP | 22 | Mi IP | MobaXterm |
| Custom TCP | TCP | 30001-30002 | 0.0.0.0/0 | NodePorts públicos de Java y Python |
| Custom TCP | TCP | 6443 | evi-ec2-sg | API K3s |
| Custom TCP | TCP | 10250 | evi-ec2-sg | Kubelet |
| Custom UDP | UDP | 8472 | evi-ec2-sg | Flannel/VXLAN |
| Custom TCP | TCP | 27017 | Mi IP o 0.0.0.0/0 | MongoDB publico |

Crear el Security Group `evi-rds-sg`.

| Tipo | Protocolo | Puerto | Origen | Uso |
|---|---|---|---|---|
| Microsoft SQL Server | TCP | 1433 | Mi IP o 0.0.0.0/0 | RDS publico |

Para el laboratorio puede abrir temporalmente `1433` y `27017` a
`0.0.0.0/0`; antes de finalizar, restrinja ambos puertos a su IP publica.
No use esas reglas permanentes en produccion.

---

## 6. Lanzar las cuatro EC2

Usar AMI **Ubuntu Server 24.04 LTS**.

| Nombre | Rol | Tipo | Etiqueta Kubernetes |
|---|---|---|---|
| k8s-master | Control plane K3s | t3.small | master |
| k8s-node-backend | Backend Java | t3.medium | role=backend1 |
| k8s-node-backendAnalitico | Backend Python | t3.small | role=backend2 |
| ec2-mongodb | MongoDB 8.0 | t3.small | no aplica |

Asigne una IP publica a `ec2-mongodb`. Para esta demostracion no se usa
solamente como dependencia interna: MongoDB 8.0 debe ser alcanzable desde
Java, Python y desde el PC mediante su IP publica.

Configuración EC2:

- VPC default.
- Security Group `evi-ec2-sg`.
- IP pública habilitada.
- Disco 30 GB gp3.
- Par de claves `.pem`.

Después de lanzar las instancias, anote:

```text
IP PUBLICA MASTER
IP PRIVADA MASTER
IP PUBLICA BACKEND JAVA
IP PUBLICA BACKEND PYTHON
IP PRIVADA MONGODB
```

---

## 7. Instalar MongoDB 8.0

Con MobaXterm, abra una sesión SSH hacia `ec2-mongodb` y ejecute:

```bash
sudo apt update
sudo apt install -y gnupg curl

curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc |
  sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg

echo "deb [ signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" |
  sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list

sudo apt update
sudo apt install -y mongodb-org
```

### Kernel Linux moderno

MongoDB puede requerir el parche de glibc `rseq` en kernels Linux recientes:

```bash
sudo mkdir -p /etc/systemd/system/mongod.service.d

printf '[Service]\nEnvironment="GLIBC_TUNABLES=glibc.pthread.rseq=1"\n' |
  sudo tee /etc/systemd/system/mongod.service.d/rseq.conf

sudo systemctl daemon-reload
```

No use `rseq=0`.

### Exponer MongoDB publicamente

```bash
sudo sed -i 's/bindIp: 127.0.0.1/bindIp: 0.0.0.0/' /etc/mongod.conf
sudo systemctl enable --now mongod
sudo systemctl status mongod --no-pager
```

Debe indicar `Active: active (running)`.

Anote la IP publica de ec2-mongodb y confirme que el Security Group
permite el puerto `27017`. La URI que usaran los backends sera:

```text
mongodb://admin:<MONGO_PASSWORD>@<MONGO_PUBLIC_IP>:27017/?authSource=admin
```

### Crear usuario administrador

```bash
mongosh --eval '
db.getSiblingDB("admin").createUser({
  user: "admin",
  pwd: "<MONGO_PASSWORD>",
  roles: ["root"]
})
'

printf "\nsecurity:\n authorization: enabled\n" |
  sudo tee -a /etc/mongod.conf

sudo systemctl restart mongod
```

### Verificar

```bash
mongosh "mongodb://admin:<MONGO_PASSWORD>@localhost:27017/?authSource=admin" \
  --eval "db.runCommand({ping:1})"
```

Debe responder `ok: 1`.

Bloquear actualizaciones que puedan cambiar el kernel durante el laboratorio:

```bash
sudo apt-mark hold linux-aws linux-image-aws linux-headers-aws
sudo systemctl disable --now unattended-upgrades
```

---

## 8. Instalar K3s

### Conectar al master

En MobaXterm:

1. **Session**.
2. **SSH**.
3. Remote host: IP pública del master.
4. Specify username: `ubuntu`.
5. Use private key: archivo `.pem`.

En el master:

```bash
curl -sfL https://get.k3s.io | sh -

sudo systemctl status k3s --no-pager
sudo cat /var/lib/rancher/k3s/server/node-token
```

Copiar el token generado.

### Unir workers

Conectarse por MobaXterm a cada worker y reemplazar la IP privada del master y el token:

```bash
curl -sfL https://get.k3s.io |
  K3S_URL=https://IP_PRIVADA_MASTER:6443 \
  K3S_TOKEN=TOKEN_GENERADO \
  sh -
```

MongoDB y RDS se configuran con acceso publico para esta guia. Los pods
pueden alcanzar ambos endpoints desde Internet usando sus endpoints publicos.

### Verificar y etiquetar nodos

Desde el master:

```bash
sudo kubectl get nodes
sudo kubectl get nodes -o wide
```

Anotar los nombres reales y etiquetarlos:

```bash
sudo kubectl label node NOMBRE_BACKEND1 role=backend1
sudo kubectl label node NOMBRE_BACKEND2 role=backend2

sudo kubectl get nodes -L role
```

Los tres workers deben aparecer en `Ready`.

---

## 9. Crear la base SQL Server

Desde el master pruebe el endpoint publico de RDS:

```bash
nc -zv -w 5 ENDPOINT_DE_RDS 1433
```

Para SSMS o Azure Data Studio desde el PC, conectese directamente con el
endpoint publico de RDS. No es necesario crear un túnel si Public access
esta habilitado y el Security Group permite su IP.

Abra SSMS o Azure Data Studio y conéctese a:

```text
Server: localhost,1433
Authentication: SQL Server Authentication
Username: admin
Password: la contraseña creada en RDS
```

Ejecute:

```sql
CREATE DATABASE losqueens_db;
GO

USE losqueens_db;
GO

IF NOT EXISTS (SELECT * FROM sys.tables WHERE name = 'sale_order')
BEGIN
    CREATE TABLE sale_order (
        id INT IDENTITY(1,1) PRIMARY KEY,
        person_id CHAR(24) NOT NULL,
        warehouse_id CHAR(24) NOT NULL,
        sale_order_date DATETIME DEFAULT GETDATE(),
        status CHAR(1) DEFAULT 'A',
        total DECIMAL(7,2) NOT NULL,
        delivery_type CHAR(2) NOT NULL,
        payment_method CHAR(2) NOT NULL,
        notes NVARCHAR(MAX) NULL
    );
END;
GO

IF NOT EXISTS (SELECT * FROM sys.tables WHERE name = 'order_details')
BEGIN
    CREATE TABLE order_details (
        id INT IDENTITY(1,1) PRIMARY KEY,
        sale_order_id INT NOT NULL,
        product_id CHAR(24) NOT NULL,
        quantity DECIMAL(5,2) NOT NULL,
        sub_total DECIMAL(7,2) NOT NULL
    );
END;
GO

IF NOT EXISTS (SELECT * FROM sys.tables WHERE name = 'stock')
BEGIN
    CREATE TABLE stock (
        id INT IDENTITY(1,1) PRIMARY KEY,
        product_id CHAR(24) NOT NULL,
        warehouse_id CHAR(24) NOT NULL,
        quantity INT NOT NULL DEFAULT 0,
        last_update DATETIME DEFAULT GETDATE(),
        status CHAR(1) DEFAULT 'A'
    );
END;
GO

IF NOT EXISTS (SELECT * FROM sys.tables WHERE name = 'stock_movement')
BEGIN
    CREATE TABLE stock_movement (
        id INT IDENTITY(1,1) PRIMARY KEY,
        order_Details_id INT NULL,
        movement_type CHAR(1) NOT NULL,
        quantity INT NOT NULL,
        reason NVARCHAR(MAX) NULL,
        movement_date DATETIME DEFAULT GETDATE(),
        person_id CHAR(24) NOT NULL,
        product_id CHAR(24) NOT NULL,
        warehouse_id CHAR(24) NOT NULL
    );
END;
GO
```

---

## 10. Crear los manifiestos Kubernetes

Desde el master:

```bash
mkdir -p ~/manifest-piero
cd ~/manifest-piero
nano 01-namespace.yml
```

### Namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: piero-sotelo-23-namespace
```

### ConfigMap Java

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: piero-sotelo-23-configmap
  namespace: piero-sotelo-23-namespace
data:
  SERVER_PORT: "8081"
  MONGO_DATABASE: losqueensagro_db
  SQL_SERVER_HOST: ENDPOINT_DE_RDS
  SQL_SERVER_PORT: "1433"
  SQL_SERVER_DATABASE: losqueens_db
```

### Secret Java y Python

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: piero-sotelo-23-secret
  namespace: piero-sotelo-23-namespace
type: Opaque
stringData:
  MONGO_URI: "mongodb://admin:<MONGO_PASSWORD>@<MONGO_PUBLIC_IP>:27017/?authSource=admin"
  DATABASE_NAME: "losqueensagro_db"
  SQL_SERVER_USERNAME: "<RDS_USERNAME>"
  SQL_SERVER_PASSWORD: "<RDS_PASSWORD>"
  SQLSERVER_USERNAME: "<RDS_USERNAME>"
  SQLSERVER_PASSWORD: "<RDS_PASSWORD>"
  SQLSERVER_HOST: "ENDPOINT_DE_RDS"
  SQLSERVER_PORT: "1433"
  SQLSERVER_DATABASE: "losqueens_db"
  SQLSERVER_DRIVER: "ODBC Driver 18 for SQL Server"
  SQLSERVER_ENCRYPT: "true"
  SQLSERVER_TRUST_SERVER_CERTIFICATE: "true"
```

`SQLSERVER_TRUST_SERVER_CERTIFICATE` debe quedar en `"true"` para esta
configuración pública de RDS. Si queda en `"false"`, el controlador ODBC
puede fallar durante la validación del certificado con:

```text
SSL Provider: certificate verify failed
```

Después de cambiar el Secret, vuelve a crear los pods para que carguen el
valor nuevo:

```bash
sudo kubectl patch secret piero-sotelo-23-secret \
  -n piero-sotelo-23-namespace \
  --type merge \
  -p '{"data":{"SQLSERVER_TRUST_SERVER_CERTIFICATE":"dHJ1ZQ=="}}'

sudo kubectl rollout restart deployment/evi-backend2-deployment \
  -n piero-sotelo-23-namespace
```

No publique claves reales en Git.

### Backend Java

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: evi-backend1-deployment
  namespace: piero-sotelo-23-namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: evi-backend1
  template:
    metadata:
      labels:
        app: evi-backend1
    spec:
      nodeSelector:
        role: backend1
      containers:
        - name: evi-backend1
          image: pierosotelo/evi-backend1:8.0
          imagePullPolicy: Always
          ports:
            - containerPort: 8081
          envFrom:
            - configMapRef:
                name: piero-sotelo-23-configmap
            - secretRef:
                name: piero-sotelo-23-secret
---
apiVersion: v1
kind: Service
metadata:
  name: evi-backend1-service
  namespace: piero-sotelo-23-namespace
spec:
  type: NodePort
  selector:
    app: evi-backend1
  ports:
    - port: 8081
      targetPort: 8081
      nodePort: 30001
```

### Backend Python

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: evi-backend2-deployment
  namespace: piero-sotelo-23-namespace
spec:
  replicas: 1
  selector:
    matchLabels:
      app: evi-backend2
  template:
    metadata:
      labels:
        app: evi-backend2
    spec:
      nodeSelector:
        role: backend2
      containers:
        - name: evi-backend2
          image: pierosotelo/evi-backend2:8.0
          imagePullPolicy: Always
          ports:
            - containerPort: 8000
          envFrom:
            - secretRef:
                name: piero-sotelo-23-secret
---
apiVersion: v1
kind: Service
metadata:
  name: evi-backend2-service
  namespace: piero-sotelo-23-namespace
spec:
  type: NodePort
  selector:
    app: evi-backend2
  ports:
    - port: 8000
      targetPort: 8000
      nodePort: 30002
```

### Aplicar todo

```bash
cd ~/manifest-piero
sudo kubectl apply -f .

sudo kubectl get pods \
  -n piero-sotelo-23-namespace \
  -o wide

sudo kubectl get svc \
  -n piero-sotelo-23-namespace
```

Los pods deben quedar en `Running`.

---

## 11. Crear el frontend en Amazon S3

El frontend React no debe ejecutarse en EC2 ni dentro de los pods. Como
el frontend se alojará en S3 y llamará directamente a los backends, primero
configura sus URLs públicas y genera el build:

```powershell
cd C:\Users\TU_USUARIO\Desktop\ASE251S4_T03-fe

npm install
```

Crea o actualiza el archivo de variables de entorno del proyecto:

```text
VITE_API_URL=http://IP_PUBLICA_BACKEND1:30001
VITE_ANALYTICS_API_URL=http://IP_PUBLICA_BACKEND2:30002
```

En la carpeta raíz de `ASE251S4_T03-fe`, crea un archivo llamado `.env`:

```text
ASE251S4_T03-fe/
  .env
  .env.example
  package.json
  src/
```

Reemplaza ambas IP públicas por las direcciones reales de las EC2 y conserva
HTTP si los backends aún están publicados mediante NodePorts HTTP. No copies
las variables al archivo `.env.example`; ese archivo solo sirve como plantilla.
Después genera el build:

```powershell
npm run build
```

El resultado debe aparecer en la carpeta `dist`. No se debe subir `node_modules`,
la carpeta `.git` ni el código fuente.

### 11.1. Crear el bucket

Desde AWS Console:

1. Abre Amazon S3.
2. Pulsa **Create bucket**.
3. En **General configuration**, usa:
   - **Region:** `US East (N. Virginia) / us-east-1`, la misma región
     utilizada por las EC2.
   - **Tipo de bucket:** `General purpose` si está disponible.
   - **Espacio de nombres:** `Global` funciona para el laboratorio. No es
     necesario usar el espacio regional.
4. En **Bucket name**, asigna un nombre único global. Ejemplos válidos:
   ```text
   losqueensagro-piero
   losqueensagro-piero-frontend
   ```
   El nombre debe ser único entre todos los buckets de AWS, usar solo letras
   minúsculas, números y guiones, y no comenzar ni terminar con guion.
5. En **Object ownership**, conserva:
   ```text
   ACLs disabled
   Bucket owner enforced
   ```
   No habilites ACL.
6. En **Block Public Access settings for this bucket**, desmarca las cuatro
   casillas para permitir la publicación del sitio. Para el laboratorio se
   necesita desactivar especialmente:
   - **Block public access to buckets and objects granted through new ACLs**.
   - **Block public access to buckets and objects granted through any ACLs**.
   - **Block public access to buckets and objects granted through new public bucket or access point policies**.
   - **Block public and cross-account access to buckets and objects through any public bucket or access point policies**.
   
   Confirma la advertencia seleccionando **I acknowledge**.
7. En **Bucket Versioning**, selecciona **Disable** para esta práctica. Puedes
   habilitarlo posteriormente, pero no es necesario.
8. En **Tags**, no agregues etiquetas obligatoriamente.
9. En **Default encryption**, conserva **SSE-S3** con la clave administrada
   por Amazon S3.
10. En **Object Lock**, conserva **Disable**.
11. Pulsa **Create bucket**.

### 11.2. Subir el frontend

1. Abre el bucket creado.
2. Pulsa **Upload**.
3. Entra en la carpeta local `dist`.
4. Selecciona su contenido completo:
   - `index.html`.
   - La carpeta `assets`.
   - Cualquier otro archivo generado dentro de `dist`.
5. Arrastra los archivos al área de carga de S3.
6. Pulsa **Upload**.

Debes subir el contenido de `dist`, no la carpeta `dist` completa.

### 11.3. Activar Static website hosting

1. Dentro del bucket, abre **Properties**.
2. Busca **Static website hosting**.
3. Pulsa **Edit**.
4. Selecciona **Enable**.
5. Selecciona **Host a static website**.
6. En **Index document**, escribe:
   ```text
   index.html
   ```
7. En **Error document**, escribe:
   ```text
   index.html
   ```
8. Pulsa **Save changes**.

AWS mostrará una URL similar a:

```text
http://losqueensagro-piero.s3-website-us-east-1.amazonaws.com
```

### 11.4. Permitir lectura pública

Dentro de **Permissions**:

1. Busca **Bucket policy**.
2. Pulsa **Edit**.
3. Agrega una política reemplazando el nombre del bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadFrontend",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::losqueensagro-piero/*"
    }
  ]
}
```

4. Pulsa **Save changes**.
5. Abre la URL del sitio estático en el navegador.

### 11.5. Configurar CORS en los backends

El navegador cargará el frontend desde el dominio de S3 y llamará directamente
a Java y Python. Ambos backends deben permitir ese origen.

Ejemplo del origen permitido:

```text
http://losqueensagro-piero.s3-website-us-east-1.amazonaws.com
```

Debe configurarse CORS para ese origen en Java y Python. También deben estar
abiertos los puertos `30001` y `30002` en el Security Group de las EC2.

#### Backend Java

El backend usa Spring WebFlux. Crea una clase de configuración dentro de
`src/main/java/pe/edu/vallegrande/losQueensAgro/config`, por ejemplo
`CorsConfig.java`:

```java
package pe.edu.vallegrande.losQueensAgro.config;

import java.util.List;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.reactive.CorsWebFilter;
import org.springframework.web.cors.reactive.UrlBasedCorsConfigurationSource;

@Configuration
public class CorsConfig {

    @Bean
    public CorsWebFilter corsWebFilter() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of(
            "http://losqueensagro-piero.s3-website-us-east-1.amazonaws.com"
        ));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(false);

        UrlBasedCorsConfigurationSource source =
            new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return new CorsWebFilter(source);
    }
}
```

Reemplaza el origen por la URL real de tu sitio estático.

#### Backend Python

Agrega el middleware CORS antes de incluir los routers en `app/main.py`:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://losqueensagro-piero.s3-website-us-east-1.amazonaws.com",
    ],
    allow_credentials=False,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

La configuración debe colocarse después de crear `app` y antes de
`app.include_router(...)`.

Después reconstruye y publica nuevamente las imágenes que tengan cambios:

```powershell
docker buildx build --platform linux/amd64 `
  -t pierosotelo/evi-backend1:8.0 `
  --push .
```

Para Python:

```powershell
docker buildx build --platform linux/amd64 `
  -t pierosotelo/evi-backend2:8.0 `
  --push .
```

Desde el master, reinicia los dos deployments:

```bash
sudo kubectl rollout restart deployment/evi-backend1-deployment \
  -n piero-sotelo-23-namespace

sudo kubectl rollout restart deployment/evi-backend2-deployment \
  -n piero-sotelo-23-namespace
```

URLs resultantes:

```text
Frontend: URL del sitio estático de S3
Java: http://IP_PUBLICA_BACKEND1:30001/swagger-ui.html
Python: http://IP_PUBLICA_BACKEND2:30002/docs
```

### 11.6. Actualizar el frontend

Cuando se modifique el frontend:

1. Ejecuta nuevamente `npm run build`.
2. Abre el bucket en S3.
3. Elimina el contenido anterior del bucket.
4. Pulsa **Upload**.
5. Vuelve a subir todo el contenido actualizado de `dist`.

Si el navegador conserva una versión anterior, usa actualización forzada con
`Ctrl+F5` o abre una ventana de incógnito.

---

## 12. Pruebas internas

### Conectividad Java

```bash
sudo kubectl run test-b1 \
  -n piero-sotelo-23-namespace \
  --rm -it \
  --image=curlimages/curl \
  --restart=Never \
  -- curl -I \
  http://evi-backend1-service:8081/swagger-ui.html
```

Resultado esperado: `302` o `200`.

### Conectividad Python

```bash
sudo kubectl run test-b2 \
  -n piero-sotelo-23-namespace \
  --rm -it \
  --image=curlimages/curl \
  --restart=Never \
  -- curl -I \
  http://evi-backend2-service:8000/docs
```

Resultado esperado: `200`.

### Ver logs

```bash
sudo kubectl logs \
  -n piero-sotelo-23-namespace \
  deployment/evi-backend1-deployment \
  --tail=100

sudo kubectl logs \
  -n piero-sotelo-23-namespace \
  deployment/evi-backend2-deployment \
  --tail=100
```

---

## 13. Pruebas de resiliencia para OAS

### Caída de pod Java o Python

```bash
sudo kubectl get pods \
  -n piero-sotelo-23-namespace

sudo kubectl delete pod NOMBRE_DEL_POD_JAVA \
  -n piero-sotelo-23-namespace

sudo kubectl get pods \
  -n piero-sotelo-23-namespace \
  -w
```

El Deployment debe recrearlo automáticamente.

### Reinicio forzado

```bash
sudo kubectl rollout restart deployment \
  evi-backend1-deployment \
  -n piero-sotelo-23-namespace

sudo kubectl rollout status deployment \
  evi-backend1-deployment \
  -n piero-sotelo-23-namespace
```

### Fallo de MongoDB

```bash
sudo systemctl stop mongod
```

Ejecute una operación desde Java o Python y registre el error.

Restaurar:

```bash
sudo systemctl start mongod
sudo systemctl status mongod --no-pager
```

### Fallo de RDS

En AWS Console:

1. Abra el Security Group `evi-rds-sg`.
2. Quite temporalmente la regla que permite `1433`.
3. Ejecuta una operación desde Java o Python.
4. Restaure la regla.
5. Repita la operación.

---

## 14. AWS Calculator

AWS Pricing Calculator se usa para estimar el costo aproximado de los recursos
que se han creado. No es necesario que las instancias estén corriendo para
hacer el cálculo.

### 14.1. Abrir el Calculator

1. Busca **AWS Pricing Calculator** en AWS Console.
2. Pulsa **Create estimate**.
3. Selecciona **My estimate** si aparece la opción.
4. Mantén la región que utilizaste, por ejemplo `US East (N. Virginia)`.

La estimación debe usar los mismos tipos de EC2, RDS y almacenamiento que
realmente creaste.

### 14.2. Agregar EC2

1. Pulsa **Add service**.
2. Busca **Amazon EC2**.
3. Pulsa **Configure**.
4. Selecciona la región correspondiente.
5. En **Tenancy**, selecciona **Shared**.
6. En **Operating system**, selecciona **Linux**.
7. En **Workload**, selecciona **Daily**, o configura el número de horas que
   estuvieron encendidas las instancias.
8. Agrega una instancia por cada tipo:

| Instancia | Cantidad | Tipo usado |
|---|---:|---|
| Master K3s | 1 | `t3.small` |
| Worker Java | 1 | `t3.medium` |
| Worker Python | 1 | `t3.small` |
| MongoDB | 1 | `t3.small` |

9. Selecciona el sistema operativo **Ubuntu** o **Linux**.
10. Agrega el almacenamiento **EBS gp3** utilizado por cada EC2.
11. Agrega el tamaño real de disco, por ejemplo `30 GB`, si ese fue el volumen.
12. Si cada EC2 tiene una Elastic IP o una IP pública fija, busca el costo de
    **Elastic IP** en la categoría correspondiente.
13. Pulsa **Add to estimate**.

Si solo quieres calcular el laboratorio, usa el mismo tiempo de uso para las
cuatro EC2. Para 24 horas/día durante un mes, configura 720 horas.

### 14.3. Agregar RDS SQL Server

1. Pulsa **Add service**.
2. Busca **Amazon RDS**.
3. Pulsa **Configure**.
4. Selecciona la región usada.
5. En motor de base de datos, selecciona **Microsoft SQL Server**.
6. Selecciona **SQL Server Express**.
7. Selecciona el despliegue `Single-AZ`.
8. En clase, usa `db.t3.micro` si esa fue la clase creada.
9. Configura el almacenamiento **General Purpose SSD (gp3)**.
10. Introduce el almacenamiento utilizado, por ejemplo `20 GB`.
11. Selecciona `On-Demand` si no compraste Instancia Reservada.
12. Configura las horas mensuales.
13. Pulsa **Add to estimate**.

Si tu RDS tiene Public access y no es free tier, el costo puede ser diferente.
No agregues Multi-AZ ni costos de I/O si no los activaste.

### 14.4. Agregar S3

1. Pulsa **Add service**.
2. Busca **Amazon S3**.
3. Selecciona **S3 Standard**.
4. Agrega el tamaño aproximado del frontend construido, por ejemplo `0.05 GB`.
5. Estima el número de solicitudes:
   - `GET`: decenas o cientos durante la presentación.
   - `PUT`: solamente las cargas realizadas desde tu PC.
6. Agrega la transferencia de datos si necesitas demostrarla.
7. Pulsa **Add to estimate**.

Para un laboratorio pequeño, S3 suele representar una parte mínima del costo.

### 14.5. Agregar ECR

1. Pulsa **Add service**.
2. Busca **Amazon Elastic Container Registry**.
3. Configura el almacenamiento usado por ambas imágenes.
4. Como aproximación inicial, agrega:

```text
Almacenamiento: 1 GB
Transferencia de datos: 0 GB
```

Ajusta el cálculo al tamaño real mostrado en ECR. El costo puede variar según
la cantidad de capas almacenadas y las copias regionales.

No agregues ECR si en la ejecución real Docker Hub fue el único registro usado.

### 14.6. Revisar el resumen

En el lateral derecho:

- Revisa el costo mensual.
- Revisa el costo anual multiplicado por 12.
- Comprueba que aparezcan:
  - EC2.
  - RDS.
  - S3.
  - ECR.

Ejemplo de resumen para la configuración descrita en esta guía:

| Recurso | Costo mensual aproximado |
|---|---:|
| EC2 Master `t3.small` | $17.98 |
| EC2 Worker Java `t3.medium` | $33.77 |
| EC2 Worker Python `t3.small` | $17.58 |
| EC2 MongoDB `t3.small` | $17.58 |
| RDS SQL Server Express `db.t3.micro` | $18.36 |
| S3 | $0.00 |
| ECR | $0.10 |
| **Total mensual** | **$103.97** |
| **Total de 12 meses** | **$1247.64** |

Los valores anteriores corresponden a instancias encendidas de forma continua
durante 720 horas mensuales, sin impuestos ni descuentos adicionales.
Reemplaza los números si utilizas otro tamaño de instancia, otra región,
otro almacenamiento o menos horas.

No agregues servicios que no hayas utilizado. Por ejemplo:

- EKS.
- MSK.
- DocumentDB.
- NAT Gateway.
- CloudFront.
- AWS Managed Grafana.

### 14.7. Guardar o exportar

1. Pulsa **Save estimate**.
2. Copia o guarda el enlace público si el laboratorio lo permite.
3. Pulsa **Export**.
4. Selecciona PDF o CSV según esté disponible.

El costo válido para el video es el que AWS Pricing Calculator muestra
después de seleccionar la región y los tipos reales creados.

---

## 15. Continuación OAS

Una vez verificadas las cuatro EC2 y los servicios de aplicación, agrega en K3s:

### Kafka

Usar Strimzi o Bitnami:

```bash
sudo kubectl create namespace kafka
```

Instalación rápida de Helm:

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

Kafka no añade otro servicio AWS si corre dentro de las EC2.

### Prometheus y Grafana

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm repo update
sudo kubectl create namespace observability

helm install monitoring \
  prometheus-community/kube-prometheus-stack \
  -n observability
```

Muestra en Grafana:

- Estado de pods.
- Reinicios.
- CPU.
- Memoria.
- Latencia.

### HPA

```bash
sudo kubectl -n piero-sotelo-23-namespace autoscale deployment \
  evi-backend1-deployment \
  --cpu-percent=50 \
  --min=1 \
  --max=5

sudo kubectl -n piero-sotelo-23-namespace get hpa
```

---

## 16. Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `ImagePullBackOff` | Imagen incorrecta o arquitectura incompatible | Repetir con `--platform linux/amd64` |
| Pod `Pending` | Falta etiqueta `role` | Revisar `kubectl get nodes -L role` |
| Java en `CrashLoopBackOff` | Endpoint RDS, SQL o Mongo incorrecto | Revisar ConfigMap, Secret y logs |
| No conecta a RDS | Falta regla `1433` | Permitir desde `evi-ec2-sg` |
| Mongo no inicia | Kernel actualizado | Mantener `rseq=1` y `apt-mark hold` |
| No abre NodePort | Security group o IP pública incorrecta | Abrir 30001-30002 y usar la IP del worker correspondiente |
| No puede entrar por SSH | Nombre de usuario o clave incorrecta | Usuario `ubuntu` y `.pem` |

Comandos comunes:

```bash
sudo kubectl get pods -n piero-sotelo-23-namespace -o wide
sudo kubectl get svc -n piero-sotelo-23-namespace
sudo kubectl describe pod POD \
  -n piero-sotelo-23-namespace
sudo kubectl rollout restart deployment NOMBRE_DEPLOYMENT \
  -n piero-sotelo-23-namespace
```

---

## 17. Lista de evidencias del video

- Cámara activa de todo el equipo.
- Consola EC2 mostrando las cuatro instancias.
- Consola RDS mostrando SQL Server disponible.
- MongoDB conectado desde `ec2-mongodb`.
- Docker Hub mostrando las dos imágenes backend `:8.0`, si se usa Docker Hub.
- Amazon S3 mostrando el bucket y el sitio estático del frontend.
- Amazon ECR mostrando las imágenes backend, si se usa ECR.
- AWS Calculator con la estimación.
- `kubectl get nodes -L role`.
- `kubectl get pods -o wide`.
- Frontend React.
- Swagger Java.
- Swagger/Python FastAPI.
- Operación CRUD.
- Consulta analítica.
- Caída y regeneración de pod.
- MongoDB o RDS desconectado y restaurado.
- Kafka y Grafana para OAS.

---

## 18. Limpieza final

Cuando terminen la demostración:

1. Detenga o termine las cuatro EC2.
2. Termine RDS.
3. Elimine el bucket S3 si lo crearon.
4. Elimine repositorios ECR si los crearon.
5. Elimine snapshots y discos no asociados.
6. Revise AWS Billing y Cost Explorer.

No elimine la VPC default compartida del laboratorio.
