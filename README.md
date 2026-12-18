# ChargeCore

**Plataforma para el control y gestión de sistemas de carga de vehículos eléctricos**

ChargeCore es una plataforma web desarrollada como proyecto de residencia profesional para el CRODE Mérida. Su propósito es centralizar la administración, supervisión y gestión de estaciones de carga para vehículos eléctricos mediante una interfaz web y la comunicación con cargadores compatibles con el protocolo OCPP.

La plataforma permite administrar empresas, usuarios, vehículos, cargadores, conectores, tarjetas NFC, sesiones de carga, mediciones y recompensas, de acuerdo con los permisos de cada perfil de usuario.

---

## 1. Características principales

- Administración de empresas y usuarios.
- Gestión de cargadores y conectores eléctricos.
- Registro y administración de vehículos.
- Administración de tarjetas NFC.
- Identificación de usuarios para iniciar sesiones de carga.
- Supervisión de sesiones y consumo de energía.
- Consulta de mediciones, eventos y estados de los cargadores.
- Generación de códigos QR para operaciones de carga.
- Sistema de recompensas para clientes.
- Administración de beneficios comerciales de ChargeCore.
- Paneles de control según el perfil del usuario.
- Configuración de protocolos de comunicación OCPP.

## 2. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Python | Lenguaje principal de desarrollo. |
| FastAPI | Desarrollo de la API y servicios del backend. |
| NiceGUI | Desarrollo de la interfaz web. |
| MongoDB Atlas | Almacenamiento de información. |
| Motor / PyMongo | Conexión y operaciones con MongoDB. |
| WebSocket | Comunicación en tiempo real con los cargadores. |
| OCPP | Protocolo de comunicación entre la plataforma y los cargadores. |
| Git y GitHub | Control de versiones y almacenamiento del código fuente. |

## 3. Arquitectura del sistema

ChargeCore utiliza una arquitectura dividida en dos componentes principales:

- **Backend:** desarrollado con FastAPI. Gestiona la lógica del sistema, autenticación, operaciones con la base de datos y comunicación OCPP.
- **Frontend:** desarrollado con NiceGUI. Proporciona la interfaz web para interactuar con las funciones de la plataforma.

Los cargadores se comunican directamente con el backend mediante conexiones WebSocket utilizando el protocolo OCPP. La información operativa se almacena en MongoDB Atlas.

## 4. Protocolos de comunicación OCPP

ChargeCore contempla las siguientes versiones del protocolo:

- **OCPP 1.6J:** comunicación mediante JSON sobre WebSocket.
- **OCPP 2.0.1:** comunicación mediante el subprotocolo `ocpp2.0.1`.
- **OCPP 2.1:** comunicación mediante el subprotocolo `ocpp2.1`.

Las versiones disponibles pueden habilitarse desde la configuración del sistema. La conexión negocia una versión habilitada que también anuncie el cargador.

La compatibilidad funcional depende de los mensajes y operaciones implementados en cada adaptador. Esto no representa una certificación oficial OCPP. OCPP 1.6 SOAP no está soportado.

## 5. Perfiles de usuario

La plataforma contempla tres perfiles principales:

| Perfil | Descripción |
|---|---|
| `superadmin` | Administración global de la plataforma, empresas, usuarios y configuración general. |
| `dueno_empresa` | Administración de los cargadores, clientes y recompensas de su empresa. |
| `cliente` | Consulta de información personal, vehículos, sesiones de carga y recompensas, además de las operaciones de carga habilitadas. |

## 6. Requisitos previos

Para ejecutar ChargeCore localmente se requiere:

- Windows 10 o superior.
- Python 3.12 (verificar con `python --version` que devuelva `3.12.x`).
- Git.
- Visual Studio Code (recomendado).
- Una instancia de MongoDB Atlas.
- Conexión a Internet para instalar dependencias y acceder a la base de datos.

## 7. Instalación y configuración

### 7.1. Descargar el proyecto

Clonar el repositorio:

```bash
git clone https://github.com/Benito-sba/Residencia_Profesional_ChargeCore.git
```

Entrar a la carpeta del proyecto:

```bash
cd Residencia_Profesional_ChargeCore
```

Si se descargó como archivo ZIP, primero se debe extraer y abrir la carpeta del proyecto en Visual Studio Code.

### 7.2. Configurar el backend

Abrir una terminal de PowerShell desde la raíz del proyecto:

```powershell
cd backend

# Crear el entorno virtual
python -m venv .venv

# Actualizar pip
.\.venv\Scripts\python.exe -m pip install --upgrade pip

# Instalar las dependencias
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Crear el archivo `.env` dentro de la carpeta `backend` y configurar las siguientes variables:

```env
MONGODB_URL=mongodb+srv://USUARIO:CONTRASENA@CLUSTER.mongodb.net/
DATABASE_NAME=csms_crode
SECRET_KEY=COLOCA_AQUI_UNA_CLAVE_SEGURA_DE_AL_MENOS_32_CARACTERES
DEBUG=False
CORS_ORIGINS=http://localhost:8080
INITIAL_ADMIN_EMAIL=admin@crode.merida
```

Sustituir los valores de ejemplo por la configuración correspondiente de MongoDB Atlas. No publicar el archivo `.env` ni compartir credenciales reales.

#### Inicialización de la base de datos (si es una instancia nueva)

Si se utiliza una base de datos vacía en MongoDB Atlas, antes de ejecutar los scripts de inicialización deben existir `MONGODB_URL` y `SECRET_KEY` en `backend/.env`, además de las demás variables necesarias.

En la carpeta `backend` se encuentran `init_db.py` y `seed_initial_company.py`. Ejecútalos antes de iniciar el servidor si necesitas crear la estructura o datos iniciales:

```powershell
.\.venv\Scripts\python.exe init_db.py
.\.venv\Scripts\python.exe seed_initial_company.py --confirm-register-tecnm
```

`init_db.py` crea los índices de MongoDB y el usuario administrador inicial si aún no existe ninguno con rol `admin`. Solicita de forma interactiva en la terminal la contraseña del administrador; el correo predeterminado es `admin@crode.merida`, salvo que se configure `INITIAL_ADMIN_EMAIL` en `backend/.env`.

`seed_initial_company.py` exige el argumento obligatorio `--confirm-register-tecnm` y registra la empresa inicial `TECNM` si todavía no existe.

*(Si ya te conectas a una base de datos previamente inicializada, puedes omitir estos scripts.)*

### 7.3. Configurar el frontend

Abrir una segunda terminal de PowerShell desde la raíz del proyecto:

```powershell
cd frontend

# Crear el entorno virtual
python -m venv .venv

# Actualizar pip
.\.venv\Scripts\python.exe -m pip install --upgrade pip

# Instalar las dependencias
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

El frontend actual lee sus variables con `os.getenv()`. No carga automáticamente un archivo `frontend/.env`, por lo que las variables deben definirse en la sesión de PowerShell antes de ejecutar `nicegui_app.py`:

```powershell
$env:CHARGECORE_API_URL="http://localhost:8000"
$env:PORT="8080"
$env:NICEGUI_STORAGE_SECRET="COLOCA_AQUI_UNA_CLAVE_SEGURA_DE_AL_MENOS_32_CARACTERES"
```

Esta variable debe apuntar a la dirección base del backend, sin agregar `/api`.

## 8. Ejecución del sistema

Para iniciar ChargeCore se deben ejecutar el backend y el frontend en terminales independientes.

### 8.1. Iniciar el backend

Abrir una terminal de PowerShell:

```powershell
cd backend
.\.venv\Scripts\python.exe start.py
```

El backend estará disponible en:

- API: http://localhost:8000
- Documentación interactiva: http://localhost:8000/docs
- Comprobación de estado: http://localhost:8000/health

### 8.2. Iniciar el frontend

Abrir otra terminal de PowerShell:

```powershell
cd frontend
.\.venv\Scripts\python.exe nicegui_app.py
```

La interfaz web estará disponible en:

http://localhost:8080

**Importante:** iniciar primero el backend y después el frontend. Ambos componentes deben permanecer en ejecución mientras se utiliza la plataforma.

### 8.3. Activación manual del entorno virtual (opcional)

También es posible activar el entorno virtual de cada componente antes de ejecutar sus archivos.

Para el backend:

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
python start.py
```

Para el frontend:

```powershell
cd frontend
.\.venv\Scripts\Activate.ps1
python nicegui_app.py
```

Si PowerShell impide la ejecución del script de activación por las políticas de ejecución, se puede utilizar directamente el intérprete:

```powershell
.\.venv\Scripts\python.exe nicegui_app.py
```

Este último método no requiere activar manualmente el entorno virtual.

## 9. Conexión de los cargadores

Los cargadores compatibles se conectan al backend mediante WebSocket.

Para una prueba dentro de una red local, la dirección de conexión debe utilizar el formato:

```text
ws://IP_DE_LA_COMPUTADORA:8000/ocpp/ID_DEL_CARGADOR
```

Ejemplo:

```text
ws://192.168.0.100:8000/ocpp/SUN-01
```

La dirección IP debe corresponder a la computadora donde se ejecuta el backend y ser accesible desde la red del cargador.

Es necesario verificar:

- Que el backend esté en ejecución.
- Que el cargador tenga configurada la dirección WebSocket correcta.
- Que el puerto 8000 esté permitido en el firewall.
- Que el identificador del cargador coincida con el registrado en ChargeCore.
- Que la configuración de autenticación sea compatible.

Para conexiones fuera de una red local se debe configurar un entorno de despliegue con HTTPS/WSS y las medidas de seguridad correspondientes.

## 10. Estructura general del proyecto

```text
Residencia_Profesional_ChargeCore/
│
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   ├── services/
│   │   ├── websocket/
│   │   └── ...
│   ├── tests/
│   ├── init_db.py
│   ├── requirements.txt
│   ├── seed_initial_company.py
│   └── start.py
│
├── frontend/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── tests/
│   ├── utils/
│   ├── nicegui_app.py
│   └── requirements.txt
│
├── .github/
│   └── workflows/
│
├── .gitignore
├── render.yaml
└── README.md
```

La estructura muestra los directorios y archivos principales. Dentro de cada componente se encuentran los módulos responsables de sus respectivas funciones.

## 11. Base de datos

ChargeCore utiliza MongoDB Atlas como sistema de almacenamiento.

La base de datos configurada para el proyecto es:

```text
csms_crode
```

Entre las colecciones utilizadas se encuentran:

- `usuarios`
- `empresas`
- `vehiculos`
- `nfc_cards`
- `cargadores`
- `sesiones`
- `recompensas`
- `eventos_ocpp`
- `heartbeats`
- `status_notifications`
- `meter_values`
- `telemetria`
- `logs`

La configuración de MongoDB debe permitir las operaciones transaccionales requeridas por el sistema. Se recomienda utilizar una implementación de Atlas compatible con transacciones.

## 12. Seguridad y recomendaciones

- No subir archivos `.env` al repositorio.
- No publicar contraseñas, tokens ni claves privadas.
- Utilizar claves secretas seguras.
- Restringir el acceso a MongoDB Atlas mediante Network Access.
- No habilitar el acceso público indiscriminado a la base de datos.
- Utilizar HTTPS y WSS en entornos de producción.
- Mantener actualizadas las dependencias del proyecto.
- Realizar respaldos periódicos de la base de datos.

## 13. Documentación adicional

Para conocer el funcionamiento y los procedimientos de ChargeCore, se recomienda consultar los siguientes documentos:

- Manual técnico.
- Manual de instalación y ejecución.
- Manual de usuario.

Estos documentos complementan la información de este repositorio y describen con mayor detalle la configuración, arquitectura y operación de la plataforma.

## 14. Autoría

**Autor:** Benito Santiago Balam Acevedo

**Carrera:** Ingeniería en Sistemas Computacionales

**Proyecto:** ChargeCore – Plataforma para el control de sistemas de carga de vehículos eléctricos.

**Institución:** Instituto Tecnológico Superior de Felipe Carrillo Puerto.

**Lugar de residencia profesional:** CRODE Mérida.

**Área:** Departamento de Diseño y Desarrollo de Equipo.

**Periodo de residencia:** 6 de julio al 6 de noviembre de 2026.

**Repositorio:** [GitHub - Residencia_Profesional_ChargeCore](https://github.com/Benito-sba/Residencia_Profesional_ChargeCore)

---

**Nota:** Este proyecto fue desarrollado con fines de residencia profesional y demostración tecnológica. Su funcionamiento depende de la configuración del entorno, los servicios externos y las capacidades de los cargadores conectados.