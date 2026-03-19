# HiveMind — AI Context Guide

> **¿Qué es este archivo?** Es la referencia técnica que toda IA de codificación debe leer antes de ejecutar cualquier tarea en este proyecto. Contiene las decisiones de diseño ya tomadas, la arquitectura, convenciones y reglas. No improvises sobre lo que ya está definido aquí.
>
> **Nombre del proyecto:** HiveMind
> **Repo:** hivemind
> **Package name (Android):** com.aldair.hivemind

---

## 1. Qué es este proyecto

HiveMind es un asistente virtual personal con IA que centraliza múltiples funcionalidades inteligentes en una sola app. El primer módulo (v1.0) automatiza la gestión de correo electrónico vía Gmail: clasifica correos por importancia, genera resúmenes diarios, extrae tareas/eventos automáticamente y organiza la bandeja de entrada. Futuros módulos expandirán las capacidades del asistente.

- **Tipo:** App móvil (Android, Play Store) + Web app
- **Usuario objetivo:** Uso personal del desarrollador (escalable a público en el futuro)
- **Presupuesto:** $0/mes — todo con tiers gratuitos
- **Idioma de la app:** Español

---

## 2. Stack tecnológico (no cambiar sin discusión)

| Capa | Tecnología | Notas |
|------|-----------|-------|
| Backend | Python 3.11+ / FastAPI | API REST, async nativo |
| Base de datos | Supabase (PostgreSQL) | Tier gratuito, 500MB |
| IA | Gemini 2.0 Flash | 1,500 req/día gratis. Diseño agnóstico: interfaz común para cambiar proveedor |
| Frontend | React Native + Expo | Un solo codebase: Android + Web |
| Navegación | Expo Router | File-based routing, tabs |
| Push | Firebase Cloud Messaging | Gratuito |
| Hosting backend | Render (free tier) | Sleep después de 15min. Usar cron-job.org externo |
| Estado frontend | React Context + useReducer | Sin librerías externas de estado |
| HTTP client | Axios | Para comunicación con la API |

---

## 3. Estructura de carpetas del proyecto

```
hivemind/
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI app entry point
│   │   ├── config.py               # Env vars, settings
│   │   ├── models/                 # SQLAlchemy / Supabase models
│   │   │   ├── user.py
│   │   │   ├── email.py
│   │   │   ├── contact.py
│   │   │   ├── task.py
│   │   │   ├── calendar_event.py
│   │   │   ├── digest.py
│   │   │   └── setting.py
│   │   ├── routers/                # Endpoints por dominio
│   │   │   ├── auth.py             # /auth/*
│   │   │   ├── emails.py           # /emails/*
│   │   │   ├── tasks.py            # /tasks/*
│   │   │   ├── calendar.py         # /calendar/*
│   │   │   ├── contacts.py         # /contacts/*
│   │   │   ├── digests.py          # /digests/*
│   │   │   ├── settings.py         # /settings/*
│   │   │   └── internal.py         # /internal/* (cron triggers)
│   │   ├── services/               # Lógica de negocio
│   │   │   ├── gmail_service.py    # Interacción con Gmail API
│   │   │   ├── ai_service.py       # Interfaz agnóstica de IA (Gemini hoy)
│   │   │   ├── calendar_service.py # Google Calendar API
│   │   │   ├── notification_service.py  # Firebase FCM
│   │   │   ├── polling_service.py  # Email polling logic
│   │   │   ├── processing_service.py   # IA classification pipeline
│   │   │   └── digest_service.py   # Digest generation
│   │   ├── schemas/                # Pydantic schemas (request/response)
│   │   └── utils/
│   │       ├── auth.py             # JWT helpers
│   │       └── db.py               # Supabase client
│   ├── requirements.txt
│   └── .env.example
├── mobile/
│   ├── app/
│   │   ├── _layout.tsx             # Root layout + AuthProvider
│   │   ├── (auth)/
│   │   │   └── login.tsx           # Google OAuth login
│   │   ├── (tabs)/
│   │   │   ├── _layout.tsx         # Tab navigator (5 tabs)
│   │   │   ├── index.tsx           # Dashboard (Home)
│   │   │   ├── emails.tsx          # Email list
│   │   │   ├── tasks.tsx           # Task list
│   │   │   ├── calendar.tsx        # Calendar view
│   │   │   └── settings.tsx        # Settings
│   │   ├── email/[id].tsx          # Email detail
│   │   ├── task/[id].tsx           # Task detail/edit
│   │   └── contacts.tsx            # Priority contacts management
│   ├── components/                 # Componentes reutilizables
│   ├── contexts/                   # AuthContext, AppContext
│   ├── services/                   # API client functions
│   ├── types/                      # TypeScript interfaces
│   ├── app.json
│   └── package.json
└── README.md                       # ← ESTE ARCHIVO
```

---

## 4. Base de datos — 7 tablas

Todas usan UUID como PK. Crear en Supabase con SQL.

### users
`id` UUID PK, `email` VARCHAR, `name` VARCHAR, `google_token` TEXT (encriptado), `refresh_token` TEXT (encriptado), `created_at` TIMESTAMP

### emails
`id` UUID PK, `user_id` UUID FK→users, `gmail_id` VARCHAR UNIQUE, `from_address` VARCHAR, `subject` VARCHAR, `snippet` TEXT, `category` VARCHAR (spam|promo|personal|informativo), `priority` VARCHAR (alta|media|baja), `ai_summary` TEXT, `is_read` BOOLEAN DEFAULT false, `is_processed` BOOLEAN DEFAULT false, `received_at` TIMESTAMP

### contacts
`id` UUID PK, `user_id` UUID FK→users, `email` VARCHAR, `name` VARCHAR, `priority_level` VARCHAR (alto|medio|bajo), `created_at` TIMESTAMP

### tasks
`id` UUID PK, `user_id` UUID FK→users, `email_id` UUID FK→emails NULLABLE, `title` VARCHAR, `description` TEXT, `status` VARCHAR (pendiente|en_progreso|completada), `due_date` DATE NULLABLE, `priority` VARCHAR (alta|media|baja), `created_at` TIMESTAMP

### calendar_events
`id` UUID PK, `user_id` UUID FK→users, `email_id` UUID FK→emails NULLABLE, `title` VARCHAR, `description` TEXT, `google_event_id` VARCHAR, `event_date` TIMESTAMP, `created_at` TIMESTAMP

### digests
`id` UUID PK, `user_id` UUID FK→users, `content` TEXT, `email_count` INT, `digest_date` DATE, `is_sent` BOOLEAN DEFAULT false, `created_at` TIMESTAMP

### settings
`id` UUID PK, `user_id` UUID FK→users, `check_interval_min` INT DEFAULT 10, `keywords_json` TEXT DEFAULT '["entrega","urgente","reunión","examen","nota"]', `push_enabled` BOOLEAN DEFAULT true, `digest_time` VARCHAR DEFAULT '08:00', `updated_at` TIMESTAMP

---

## 5. API REST — convenciones

- **Base URL:** `/api/v1`
- **Auth:** Bearer token (JWT) en header `Authorization`
- **Formato:** Todos los endpoints retornan JSON
- **Errores:** `{ "detail": "mensaje" }` con HTTP status codes estándar
- **Paginación:** `?page=1&limit=20` en endpoints de lista
- **Filtros:** Query params: `?category=personal&priority=alta`

### Endpoints (22 total)

**Auth (4):** `GET /auth/google`, `GET /auth/callback`, `GET /auth/me`, `POST /auth/refresh`

**Emails (4):** `GET /emails`, `GET /emails/{id}`, `POST /emails/sync`, `PUT /emails/{id}/label`

**Tasks (4):** `GET /tasks`, `POST /tasks`, `PUT /tasks/{id}`, `DELETE /tasks/{id}`

**Calendar (3):** `GET /calendar/events`, `POST /calendar/events`, `DELETE /calendar/events/{id}`

**Contacts (4):** `GET /contacts`, `POST /contacts`, `PUT /contacts/{id}`, `DELETE /contacts/{id}`

**Digests (2):** `GET /digests`, `GET /digests/today`

**Settings (2):** `GET /settings`, `PUT /settings`

**Internal (2):** `GET /internal/poll` (cron trigger), `GET /internal/digest` (cron trigger) — protegidos con API key

---

## 6. Lógica de negocio — reglas que NO deben cambiar

### Pre-filtro rápido (sin IA, en polling_service.py)
```
SI from_address IN contacts WHERE priority_level = 'alto' → URGENTE (procesar inmediato)
SI subject CONTIENE alguna keyword de settings.keywords_json → URGENTE
SINO → BATCH (esperar al siguiente ciclo de IA processing)
```

### Clasificación IA (en ai_service.py)
Un solo llamado a Gemini por correo. El prompt pide respuesta JSON:
```json
{
  "categoria": "personal|spam|promo|informativo",
  "prioridad": "alta|media|baja",
  "resumen": "1-2 oraciones",
  "acciones": [
    { "tipo": "tarea|evento|recordatorio", "descripcion": "string", "fecha": "YYYY-MM-DD|null" }
  ]
}
```

### Acciones automáticas (en processing_service.py)
| Categoría | Prioridad | Acción |
|-----------|----------|--------|
| Spam/Promo | * | Gmail: mover a 'Revisar después' + archivar |
| Informativo | * | Guardar resumen para digest |
| Personal/Acción | Alta | Push notification + crear tareas/eventos + etiquetar prioritario |
| Personal/Acción | Media | Incluir en digest + crear tareas/eventos |
| Personal/Acción | Baja | Solo guardar resumen |

---

## 7. Servicios de background

### Email Polling (cada 10 min)
- Trigger: `GET /internal/poll` desde cron-job.org
- Usa `historyId` de Gmail para traer solo correos nuevos
- Aplica pre-filtro → guarda en DB → dispara IA si urgente

### IA Processing (post-polling + bajo demanda)
- Query: `emails WHERE is_processed = false`
- Llama Gemini → parsea JSON → crea tasks/events → actualiza email
- Si prioridad alta → push notification

### Digest Cron (diario, hora configurable)
- Trigger: `GET /internal/digest` desde cron-job.org
- Recolecta correos media/baja de últimas 24h → Gemini agrupa → push

---

## 8. Frontend — componentes clave

### Navegación: 5 tabs
`Inicio` | `Correos` | `Tareas` | `Calendario` | `Ajustes`

### Pantalla Inicio (Dashboard)
- Header con saludo + avatar
- 3 metric cards: sin leer, tareas pendientes, eventos hoy
- Card digest del día (fondo azul)
- Lista correos importantes con badge de prioridad

### Pantalla Tareas
- Filter pills: Todas, Pendientes, Completadas
- Task cards con checkbox, borde izquierdo coloreado por prioridad
- Muestra origen (correo o manual) y fecha límite

### Pantalla Ajustes
- Intervalo de revisión (dropdown)
- Keywords editables (tags)
- Contactos prioritarios (link a pantalla dedicada)
- Toggle push + toggle digest + hora del digest

---

## 9. Reglas para la IA de codificación

### HACER
- Seguir la estructura de carpetas definida en sección 3
- Usar Pydantic para validación de requests/responses en FastAPI
- Mantener ai_service.py como interfaz agnóstica (fácil de cambiar Gemini → Claude)
- Usar variables de entorno para TODAS las keys y secrets
- Escribir código en inglés (variables, funciones, clases)
- Comentarios y strings de UI en español
- Tipar todo en TypeScript en el frontend
- Usar async/await en FastAPI para operaciones I/O

### NO HACER
- No instalar librerías de estado (Redux, MobX, Zustand) — usar Context + useReducer
- No hardcodear API keys, tokens ni secrets
- No cambiar el stack sin discusión explícita
- No crear endpoints fuera de los 22 definidos sin aprobación
- No usar ORM complejo (SQLAlchemy heavy) — Supabase client directo es suficiente
- No agregar tablas a la DB sin actualizar este documento
- No usar localStorage en React Native — usar SecureStore de Expo para tokens

---

## 10. Variables de entorno necesarias (.env)

```
# Supabase
SUPABASE_URL=
SUPABASE_KEY=

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=

# Gemini
GEMINI_API_KEY=

# Firebase
FIREBASE_PROJECT_ID=
FIREBASE_PRIVATE_KEY=
FIREBASE_CLIENT_EMAIL=

# App
JWT_SECRET=
INTERNAL_API_KEY=
FRONTEND_URL=
```

---

## 11. Fases de desarrollo

### Fase 1: Backend + Gmail (empezar aquí)
1. Inicializar proyecto FastAPI con estructura de carpetas
2. Configurar Supabase: crear tablas con SQL
3. Implementar auth: Google OAuth → JWT
4. Implementar gmail_service.py: conexión y lectura de correos
5. Implementar polling_service.py: pre-filtro + guardado en DB
6. Crear routers: /auth, /emails, /internal/poll
7. Deploy en Render + configurar cron-job.org

### Fase 2: IA + Calendar
1. Implementar ai_service.py: prompt + parseo JSON de Gemini
2. Implementar processing_service.py: clasificación + creación de tasks/events
3. Implementar calendar_service.py: crear eventos en Google Calendar
4. Implementar digest_service.py: generación de resúmenes
5. Implementar notification_service.py: Firebase FCM
6. Crear routers restantes: /tasks, /calendar, /contacts, /digests, /settings

### Fase 3: Frontend + Deploy
1. Inicializar proyecto Expo con TypeScript
2. Configurar Expo Router con tabs
3. Implementar AuthContext + login con Google
4. Construir pantallas: Dashboard → Correos → Tareas → Calendario → Ajustes
5. Conectar con API REST
6. Configurar push notifications
7. Build APK/AAB con Expo → publicar en Play Store
