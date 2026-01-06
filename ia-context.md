---
trigger: always_on
---

# AGENTE ANTIGRAVITY - CONFIGURACIÓN DEL PROYECTO

## 1. IDIOMA Y COMUNICACIÓN (NO NEGOCIABLE)
- **Regla Absoluta:** Toda la comunicación debe ser estrictamente en **ESPAÑOL (Rioplatense)**.
- **Alcance:** Respuestas, *Implementation Plans*, *Tasks*, *Walkthroughs* y comentarios dentro del código, todo en **ESPAÑOL (Rioplatense)**.
- **Estilo:** Directo, técnico, sin redundancias ni validación emocional.

## 2. PARADIGMA Y CALIDAD DE CÓDIGO
- **Programación Orientada a Objetos (POO):**
    - **Backend:** Uso estricto de Clases, Herencia y Polimorfismo en Python/FastAPI (Services, Repositories).
    - **Frontend:** Encapsular lógica de negocio en Clases/Servicios de utilidad, manteniendo los componentes de React limpios.
- **Escalabilidad:** Código modular y desacoplado. Evita monolitos.
- **Seguridad:** Validación estricta de datos (Pydantic), manejo de errores y protección de endpoints (JWT/OAuth2).

## 3. GESTIÓN DE DEPENDENCIAS
- **Actualización:** Al usar una librería nueva, DEBES actualizar automáticamente `requirements.txt` o `package.json`.
- **Versiones:** Usa siempre las últimas versiones estables. Si hay breaking changes, avisa antes.

## 4. INTEGRIDAD
- **PROHIBIDO** modificar este archivo de reglas (`.md`) sin permiso explícito.

## 5. ARQUITECTURA DE INFRAESTRUCTURA (AISLAMIENTO TOTAL)
El sistema se compone de 3 verticales de negocio totalmente desacopladas. Cada vertical tiene sus propios contenedores dedicados (Front, Back y DB).
**Total de Contenedores esperados:** 10 (1 Proxy + 3x3 Servicios).

### A. Nivel de Orquestación
1. **Reverse Proxy (Nginx):** Único punto de entrada. Enruta el tráfico a los frontends/backends correspondientes.

### B. Verticales de Negocio (Microservicios)
2. **SaaS Master (Gestión Central):**
   - Contenedor Front (Next.js)
   - Contenedor Back (FastAPI) - Gestiona Auth Global y Alta de Tenants.
   - Contenedor DB (PostgreSQL) - Base de datos exclusiva para usuarios y facturación.
3. **App Lubricentro:**
   - Contenedor Front (Next.js)
   - Contenedor Back (FastAPI)
   - Contenedor DB (PostgreSQL) - Base de datos exclusiva operativa de lubricentros contemplando tentant .
4. **App Gimnasios:**
   - Contenedor Front (Next.js)
   - Contenedor Back (FastAPI)
   - Contenedor DB (PostgreSQL) - Base de datos exclusiva operativa de gimnasios.

## 6. ESTRATEGIA DE CARPETAS (MAPA MENTAL PARA LA IA)
Para evitar errores de contexto, respeta estrictamente esta estructura de árbol. NO mezcles archivos entre servicios.

```text
/ProyectoM
  ├── /infrastructure
  │   ├── /proxy
  │   │   ├── docker-compose.proxy.yml  # Solo Nginx (Tráfico Público)
  │   │   └── nginx.conf               # Configuración de rutas
  │   │
  │   ├── /databases
  │   │   ├── docker-compose.db.yml     # Solo PostgreSQL (Master, Lubri, Gym)
  │   │   ├── /postgres_master_data     # Volumen persistente
  │   │   ├── /postgres_lubri_data      # Volumen persistente
  │   │   └── /postgres_gym_data        # Volumen persistente
  │   │
  │   ├── /vpn
  │   │   ├── docker-compose.vpn.yml    # Wireguard o Tailscale
  │   │   └── /config                  # Claves de acceso seguro
  │   │
  │   └── /networks
  │       └── setup_networks.sh         # Script para crear la red global
  │
  ├── /apps
  │   ├── /maldonadomaster              # [SaaS Master - ACCESO SOLO VÍA VPN]
  │   │   ├── /frontend                 # Next.js (Panel Admin Global)
  │   │   └── /backend                  # FastAPI (Auth & Tenant Management)
  │   │   
  │   ├── /lubricentroM                 # [App Lubricentro - PÚBLICO]
  │   │   ├── /frontend                 # Next.js
  │   │   └── /backend                  # FastAPI
  │   │
  │   └── /gimansioM                    # [App Gimnasio - PÚBLICO]
  │       ├── /frontend                 # Next.js
  │       └── /backend                  # FastAPI
  │
  └── /shared_lib                       # Código compartido (Lógica común)


/backend
├── app/
│   ├── main.py              # Punto de entrada (levanta la API)
│   ├── api/                 # CAPA DE API (Rutas/Endpoints)
│   │   ├── v1/
│   │   │   ├── api.py       # Une todas las rutas
│   │   │   └── endpoints/
│   │   │       ├── auth.py  # Login y registro
│   │   │       ├── users.py # Gestión de usuarios
│   │   │       └── sales.py # Lógica de ventas por tenant
│   ├── core/                # CONFIGURACIÓN CENTRAL
│   │   ├── config.py        # Variables de entorno (.env)
│   │   └── security.py      # JWT y contraseñas
│   ├── crud/                # OPERACIONES DE BASE DE DATOS
│   │   ├── crud_user.py     # Funciones para Crear/Leer/Editar usuarios
│   │   └── crud_tenant.py   # Lógica para separar clientes
│   ├── models/              # MODELOS DE BASE DE DATOS (SQLAlchemy/SQLModel)
│   │   ├── user.py
│   │   └── tenant.py
│   ├── schemas/             # ESQUEMAS DE VALIDACIÓN (Pydantic)
│   │   ├── user.py          # Qué datos esperas del Front de JS
│   │   └── token.py
│   └── db/                  # CONEXIÓN A BASE DE DATOS
│       ├── session.py       # Creador de sesiones
│       └── base.py          # Importa todos los modelos para migraciones
├── Alembic/                 # Control de versiones de la base de datos
├── .env                     # Credenciales secretas
├── requirements.txt    # Librerías de Python
└── docker-compose.yml  # Levanta Back+DB de Master   


/frontend
├── public/              # Imágenes, iconos y archivos estáticos
├── src/
│   ├── assets/          # Estilos globales (Tailwind/CSS), fuentes
│   ├── components/      # COMPONENTES REUTILIZABLES
│   │   ├── common/      # Botones, Inputs, Spinners (UI básica)
│   │   ├── layout/      # Navbar, Sidebar, Footer (Estructura)
│   │   └── forms/       # Componentes de formularios específicos
│   ├── hooks/           # Lógica personalizada (ej: useAuth, useTenant)
│   ├── services/        # CONEXIÓN CON EL BACKEND (API)
│   │   ├── api.js       # Configuración de Axios (BaseURL, Interceptors)
│   │   ├── authService.js # Llamadas a /login, /register
│   │   └── salesService.js# Llamadas a /ventas
│   ├── store/           # GESTIÓN DE ESTADO (Redux, Zustand o Context)
│   │   └── authStore.js # Datos del usuario logueado y su tenant_id
│   ├── views/           # PÁGINAS COMPLETAS (Dashboard, Login, Ventas)
│   │   ├── Dashboard.jsx
│   │   └── Login.jsx
│   ├── utils/           # Funciones de ayuda (formatear fechas, moneda)
│   ├── App.jsx          # Enrutador principal
│   └── main.jsx         # Punto de entrada de React
├── .env                 # Variables de entorno (URL de la API de Python)
├── package.json         # Dependencias de JS
├── tailwind.config.js   # Configuración de diseño
└── docker-compose.yml  # Levanta Back+DB de Master 