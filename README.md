# H2 Tarea 7 — Desarrollo y explicación de Frameworks
## Gestor de Tareas Full-Stack: React + Django

**Proyecto académico** que demuestra la integración funcional entre **React** (frontend) y **Django + Django REST Framework** (backend), con explicación clara del rol de cada framework y buenas prácticas de organización del código.

---

## 1. Arquitectura del Proyecto

```
H2T7-React-Django/
├── backend/                 # Configuración del proyecto Django
│   ├── settings.py          # CORS, DRF, apps instaladas
│   ├── urls.py              # Rutas principales → /api/
│   └── ...
├── tasks/                   # Aplicación Django (dominio de negocio)
│   ├── models.py            # Modelo Task (ORM)
│   ├── serializers.py       # Conversión Modelo ↔ JSON
│   ├── views.py             # ViewSet CRUD (lógica de API)
│   ├── urls.py              # Router de DRF
│   ├── admin.py             # Panel de administración
│   └── migrations/
├── frontend/                # Aplicación React (Vite)
│   ├── src/
│   │   ├── App.jsx          # Componente principal + lógica UI
│   │   ├── App.css          # Estilos
│   │   └── ...
│   └── package.json
├── manage.py
├── requirements.txt
└── README.md                # Este documento
```

### Diagrama de flujo de datos

```
┌─────────────────────┐          HTTP (JSON)          ┌─────────────────────────┐
│                     │  ──────────────────────────►  │                         │
│   React (Frontend)  │                               │  Django + DRF (Backend) │
│                     │  ◄──────────────────────────  │                         │
│  - Componentes UI   │          HTTP (JSON)          │  - Models (ORM)         │
│  - Estado local     │                               │  - Serializers          │
│  - Eventos usuario  │                               │  - ViewSets / API       │
│  - Fetch API        │                               │  - Validaciones         │
└─────────────────────┘                               │  - Base de datos        │
                                                      └─────────────────────────┘
```

---

## 2. Rol de cada Framework en la Arquitectura

### 2.1 Django (Backend) — El “cerebro” y la “memoria”

**Django** es un framework web de alto nivel escrito en Python. En este proyecto cumple el rol de **backend completo**:

| Responsabilidad              | Cómo se implementa en el proyecto                          |
|-----------------------------|------------------------------------------------------------|
| Persistencia de datos       | Modelo `Task` + ORM de Django + SQLite (fácil de migrar a PostgreSQL) |
| Lógica de negocio           | Validaciones del modelo + lógica en el ViewSet             |
| Exposición de API REST      | Django REST Framework (`ModelViewSet` + `DefaultRouter`)   |
| Seguridad y CORS            | `django-cors-headers` + configuración en `settings.py`     |
| Administración              | Panel `/admin/` generado automáticamente                   |
| Organización del código     | Apps independientes (`tasks/`), separación de concerns     |

**Ventajas que aporta Django aquí:**
- Productividad (“batteries included”)
- ORM potente y migraciones automáticas
- Seguridad por defecto (CSRF, XSS, SQL injection)
- Escalabilidad y madurez del ecosistema

### 2.2 React (Frontend) — La “cara” y la “interactividad”

**React** es una biblioteca (comúnmente llamada framework en contextos académicos) para construir interfaces de usuario. En este proyecto es el **frontend**:

| Responsabilidad              | Cómo se implementa en el proyecto                          |
|-----------------------------|------------------------------------------------------------|
| Interfaz de usuario         | Componentes funcionales (`App.jsx`) + JSX                  |
| Estado de la aplicación     | Hooks `useState` y `useEffect`                             |
| Comunicación con backend    | `fetch` nativo hacia `http://localhost:8000/api/tasks/`    |
| Interactividad              | Formularios controlados, checkboxes, botones de acción     |
| Experiencia de usuario      | Actualización optimista, feedback visual, diseño responsive|

**Ventajas que aporta React aquí:**
- Componentes reutilizables y declarativos
- Actualización eficiente del DOM (Virtual DOM)
- Ecosistema moderno (Vite para desarrollo rápido)
- Separación clara entre presentación y datos

### 2.3 Integración entre ambos

La integración se realiza mediante una **API REST**:

1. React envía peticiones HTTP (GET, POST, PUT, PATCH, DELETE).
2. Django REST Framework recibe la petición, valida los datos con el Serializer, interactúa con el modelo y responde en JSON.
3. React recibe el JSON, actualiza su estado y re-renderiza la UI.

**Configuración clave de integración:**
- `CORS_ALLOWED_ORIGINS` en Django permite peticiones desde el puerto de Vite (5173).
- El frontend apunta a `http://localhost:8000/api/tasks/`.
- No se comparte código entre frontend y backend (arquitectura desacoplada).

---

## 3. Buenas prácticas de organización del código aplicadas

1. **Separación de concerns**: frontend y backend en carpetas independientes.
2. **Apps de Django por dominio**: la lógica de tareas vive en `tasks/`.
3. **Serializers dedicados**: no se expone el modelo crudo.
4. **ViewSets + Routers**: menos código boilerplate, endpoints consistentes.
5. **Variables de configuración centralizadas** (`settings.py` y constante `API_URL`).
6. **.gitignore** completo (node_modules, venv, db.sqlite3, etc.).
7. **requirements.txt** y `package.json` para reproducibilidad.
8. **Comentarios técnicos** en el código explicando el rol de cada pieza.
9. **Código legible y modular** (funciones pequeñas, nombres descriptivos).
10. **Diseño responsive** y feedback visual al usuario.

---

## 4. Cómo ejecutar el proyecto

### Backend (Django)

```bash
# Desde la raíz del proyecto
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser  # Opcional (para /admin/)
python manage.py runserver
```

API disponible en: **http://localhost:8000/api/tasks/**

### Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

Aplicación disponible en: **http://localhost:5173**

---

## 5. Endpoints de la API

| Método | URL                     | Descripción                |
|--------|-------------------------|----------------------------|
| GET    | /api/tasks/             | Listar todas las tareas    |
| POST   | /api/tasks/             | Crear nueva tarea          |
| GET    | /api/tasks/{id}/        | Detalle de una tarea       |
| PUT    | /api/tasks/{id}/        | Actualizar completa        |
| PATCH  | /api/tasks/{id}/        | Actualizar parcial         |
| DELETE | /api/tasks/{id}/        | Eliminar tarea             |

---

## 6. Evidencia de integración funcional

- El frontend consume datos reales del backend.
- Crear, editar, marcar como completada y eliminar se reflejan inmediatamente en la base de datos.
- El panel de administración de Django (`/admin/`) muestra los mismos datos.
- CORS está configurado correctamente para desarrollo local.

---

## 7. Conclusión

Este proyecto demuestra que **React y Django no compiten**, sino que se complementan:

- **Django** aporta robustez, seguridad, ORM y velocidad de desarrollo en el backend.
- **React** aporta una experiencia de usuario moderna, reactiva y mantenible en el frontend.

La arquitectura resultante es **desacoplada, escalable y profesional**, alineada con las mejores prácticas de desarrollo full-stack actual.

---

**Entrega:** Este repositorio + documento PDF con explicación técnica y enlace al repositorio.
