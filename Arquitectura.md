# Arquitectura

## Descripción General

GLUD-Git sigue una arquitectura simple orientada al aprendizaje de desarrollo backend, control de versiones y automatización CI/CD.

El sistema se divide en tres capas principales:

- Frontend
- Backend
- Persistencia de datos

---

## Frontend

La capa de frontend está desarrollada utilizando HTML y CSS puro.

Su responsabilidad es:

- Mostrar interfaces básicas al usuario
- Enviar solicitudes HTTP al backend
- Mostrar información recibida desde la API

Archivos principales:

- `frontend/index.html`
- `frontend/clients.html`
- `frontend/routines.html`
- `frontend/styles.css`

---

## Backend

El backend está construido con FastAPI.

Responsabilidades:

- Exponer endpoints REST
- Validar solicitudes
- Gestionar lógica del sistema
- Leer y escribir información en archivos JSON

Archivo principal:

- `app/main.py`

Rutas organizadas en:

- `app/routes/clients.py`
- `app/routes/routines.py`
- `app/routes/progress.py`

---

## Persistencia de Datos

El proyecto utiliza archivos JSON como almacenamiento local.

Objetivo:

- Mantener simplicidad académica
- Evitar complejidad innecesaria de bases de datos
- Facilitar pruebas y trazabilidad

Archivos utilizados:

- `clients.json`
- `routines.json`
- `progress.json`

Ubicación:

- `app/data/`

---

## Flujo General del Sistema

1. El usuario interactúa con el frontend
2. El frontend envía solicitudes HTTP a FastAPI
3. FastAPI procesa la lógica
4. El backend consulta o modifica archivos JSON
5. La respuesta retorna al frontend

---

## Organización Modular

El proyecto utiliza separación modular por responsabilidades:

| Módulo | Responsabilidad |
|---|---|
| `main.py` | Inicialización de la aplicación |
| `routes/` | Endpoints REST |
| `utils.py` | Funciones reutilizables |
| `data/` | Persistencia JSON |
| `frontend/` | Interfaz gráfica |

---

## Principios de Diseño

- Simplicidad
- Modularidad
- Trazabilidad
- Facilidad de mantenimiento
- Aprendizaje práctico de Git y CI/CD

---

## Arquitectura de Desarrollo

El proyecto sigue prácticas modernas de desarrollo:

- Feature Branch Workflow
- Pull Requests
- Conventional Commits
- CI/CD automatizado
- Versionado mediante Tags