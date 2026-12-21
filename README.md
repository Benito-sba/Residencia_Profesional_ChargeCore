# ChargeCore

**Plataforma para el control y gestión de sistemas de carga de vehículos eléctricos.**

ChargeCore es una plataforma web desarrollada como proyecto de residencia profesional para el CRODE Mérida. Permite administrar empresas, usuarios, vehículos, cargadores, tarjetas NFC, sesiones de carga y recompensas mediante una interfaz web y comunicación OCPP.

## 1. Tecnologías utilizadas

- **Python 3.12:** Lenguaje de desarrollo.
- **FastAPI:** Backend y API.
- **NiceGUI:** Interfaz web.
- **MongoDB Atlas:** Base de datos.
- **WebSocket y OCPP:** Comunicación con los cargadores.
- **Git y GitHub:** Control de versiones.

## 2. Perfiles de usuario

| Perfil | Función |
|---|---|
| `superadmin` | Administración general de la plataforma. |
| `dueno_empresa` | Gestión de cargadores, clientes y recompensas de su empresa. |
| `cliente` | Consulta de vehículos, sesiones de carga y recompensas. |

## 3. Requisitos previos

Antes de instalar el proyecto, es necesario contar con:

- Windows 10 o superior.
- Python 3.12.
- Git.
- Visual Studio Code.
- Una cuenta de MongoDB Atlas.
- Conexión a Internet.

## 4. Instalación y configuración

### 4.1. Descargar y abrir el proyecto
 
 

1. Descargar el proyecto desde GitHub:

git clone https://github.com/Benito-sba/Residencia_Profesional_ChargeCore.git

2. Extraer el archivo ZIP en una ubicación de la computadora, si se descargó comprimido.
3. Abrir Visual Studio Code.
4. Seleccionar **Archivo → Abrir carpeta**.
5. Buscar y seleccionar la carpeta principal `Residencia_Profesional_ChargeCore`.
6. Esperar a que Visual Studio Code cargue los archivos del proyecto.

La carpeta principal debe contener, entre otros elementos, las carpetas `backend` y `frontend`.

**Abrir la terminal:**

En Visual Studio Code, seleccionar el menú **Terminal → Nueva terminal**.

Se recomienda utilizar PowerShell como terminal. Los comandos de esta guía deben copiarse y ejecutarse uno por uno, esperando a que termine cada operación antes de continuar.

### 4.2. Configurar el backend

El backend se encarga de la lógica del sistema, la API, la conexión con MongoDB y la comunicación con los cargadores.

**Paso 1. Entrar a la carpeta backend.**

En la terminal de Visual Studio Code, ejecutar:

```powershell
cd backend
```

**Paso 2. Crear el entorno virtual.**

Este entorno permite instalar las dependencias del backend de forma independiente.

```powershell
python -m venv .venv
```

**Paso 3. Actualizar pip.**

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

**Paso 4. Instalar las dependencias.**

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Esperar a que finalice la instalación antes de continuar.

**Paso 5. Crear el archivo de configuración `.env`.**

Dentro de la carpeta `backend`, crear un archivo nuevo con el nombre:

```text
.env
```

Para crearlo desde Visual Studio Code:

1. Ubicar la carpeta `backend` en el explorador de archivos.
2. Hacer clic derecho sobre ella.
3. Seleccionar **Nuevo archivo**.
4. Escribir `.env` como nombre del archivo.
5. Abrirlo y pegar la siguiente configuración:

```env
MONGODB_URL=mongodb+srv://USUARIO:CONTRASENA@CLUSTER.mongodb.net/
DATABASE_NAME=csms_crode
SECRET_KEY=COLOCA_UNA_CLAVE_SEGURA_DE_AL_MENOS_32_CARACTERES
DEBUG=False
CORS_ORIGINS=http://localhost:8080
INITIAL_ADMIN_EMAIL=admin@crode.merida
```

**Paso 6. Configurar MongoDB Atlas.**

Se deben sustituir los valores de ejemplo por los datos correspondientes a la instancia de MongoDB Atlas:

- `MONGODB_URL`: Cadena de conexión proporcionada por MongoDB Atlas.
- `DATABASE_NAME`: Nombre de la base de datos. Para este proyecto se utiliza `csms_crode`.
- `SECRET_KEY`: Clave secreta propia, segura y de al menos 32 caracteres.
- `INITIAL_ADMIN_EMAIL`: Correo que se utilizará para el administrador inicial.

Guardar los cambios del archivo `.env`.

**Importante:** se de utilizar sus propias credenciales de MongoDB Atlas. No se deben utilizar ni compartir credenciales personales.

### 4.3. Inicializar la base de datos

Este procedimiento se realiza cuando se utiliza una base de datos nueva o todavía no inicializada.

Los comandos deben ejecutarse desde la carpeta `backend`.

**Paso 1. Preparar la base de datos y crear el administrador inicial.**

```powershell
.\.venv\Scripts\python.exe init_db.py
```

El script prepara los índices de MongoDB y permite registrar el administrador inicial si todavía no existe uno con el rol correspondiente.

Durante el proceso, se solicitará ingresar una contraseña para el administrador desde la terminal.

El correo predeterminado es `admin@crode.merida`, salvo que se haya configurado otro mediante `INITIAL_ADMIN_EMAIL`.

**Paso 2. Registrar la empresa inicial TECNM.**

Una vez terminado el primer procedimiento, ejecutar:

```powershell
.\.venv\Scripts\python.exe seed_initial_company.py --confirm-register-tecnm
```

Este script registra la empresa TECNM si todavía no existe.



### 4.4. Configurar el frontend

El frontend es la interfaz web mediante la cual los usuarios interactúan con ChargeCore.

Para configurarlo, se debe abrir una segunda terminal en Visual Studio Code.

**Paso 1. Abrir una segunda terminal.**

En el menú superior, seleccionar **Terminal → Nueva terminal**.

La nueva terminal debe iniciar en la carpeta principal del proyecto.

**Paso 2. Entrar a la carpeta frontend.**

```powershell
cd frontend
```

**Paso 3. Crear el entorno virtual.**

```powershell
python -m venv .venv
```

**Paso 4. Actualizar pip.**

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

**Paso 5. Instalar las dependencias.**

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Esperar a que termine la instalación.

**Paso 6. Configurar las variables de entorno.**

En esta misma terminal de PowerShell, ejecutar los siguientes comandos uno por uno:

```powershell
$env:CHARGECORE_API_URL="http://localhost:8000"
```

```powershell
$env:PORT="8080"
```

```powershell
$env:NICEGUI_STORAGE_SECRET="COLOCA_UNA_CLAVE_SEGURA_DE_AL_MENOS_32_CARACTERES"
```

La variable `CHARGECORE_API_URL` indica la dirección del backend. La variable `PORT` establece el puerto de la interfaz web y `NICEGUI_STORAGE_SECRET` define una clave secreta para el almacenamiento de sesiones de NiceGUI.

Se debe sustituir el valor de `NICEGUI_STORAGE_SECRET` por una clave segura propia.

**Importante:** Estas variables se configuran directamente en PowerShell y deben establecerse nuevamente cuando se abra una nueva terminal.

## 5. Ejecución del sistema

Una vez instalados y configurados ambos componentes, se puede iniciar ChargeCore.

Para ello, se necesitan dos terminales independientes en Visual Studio Code.

### 5.1. Iniciar el backend

En la primera terminal, ubicada dentro de la carpeta `backend`, ejecutar:

```powershell
.\.venv\Scripts\python.exe start.py
```

Esperar a que el servidor inicie correctamente.

El backend estará disponible en:

- API: http://localhost:8000
- Documentación de la API: http://localhost:8000/docs
- Estado del servidor: http://localhost:8000/health

No cerrar esta terminal mientras se utiliza el sistema.

### 5.2. Iniciar el frontend

En la segunda terminal, ubicada dentro de la carpeta `frontend`, ejecutar:

```powershell
.\.venv\Scripts\python.exe nicegui_app.py
```

Esperar a que la interfaz web inicie correctamente.

Abrir el navegador y acceder a:

**http://localhost:8080**

Desde esta dirección se podrá ingresar a la plataforma ChargeCore.

**Importante:**

- Primero debe iniciarse el backend.
- Después debe iniciarse el frontend.
- Ambos componentes deben permanecer ejecutándose.
- Para detener los servidores, utilizar `Ctrl + C` en sus respectivas terminales.

