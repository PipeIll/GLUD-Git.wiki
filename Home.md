# GLUD-Git — Plataforma Web para Coaches Personales

## Descripción General

GLUD-Git es un proyecto académico orientado al aprendizaje de Git, GitHub, CI/CD y desarrollo colaborativo de software.

El sistema consiste en una plataforma web básica para coaches personales, permitiendo gestionar clientes, rutinas y seguimiento de progreso mediante una API REST desarrollada con FastAPI.

El proyecto utiliza almacenamiento simple basado en archivos JSON, evitando dependencias de bases de datos para priorizar simplicidad, trazabilidad y enfoque académico.

---

## Objetivos del Proyecto

- Aplicar flujos de trabajo colaborativos con Git y GitHub
- Implementar Conventional Commits
- Trabajar mediante Feature Branch Workflow
- Utilizar Pull Requests documentados
- Automatizar validaciones mediante CI/CD
- Mantener trazabilidad completa del desarrollo
- Construir una API REST funcional utilizando FastAPI

---

## Stack Tecnológico

| Tecnología | Uso |
|---|---|
| Python 3.12 | Backend |
| FastAPI | API REST |
| Uvicorn | Servidor ASGI |
| HTML/CSS | Frontend |
| JSON | Persistencia de datos |
| GitHub Actions | Automatización CI/CD |
| Git & GitHub | Control de versiones y trabajo colaborativo |

---

## Arquitectura General

### Frontend
Interfaz desarrollada en HTML y CSS para interacción básica con la plataforma.

### Backend
API REST construida con FastAPI, encargada de la lógica de negocio y gestión de datos.

### Persistencia
Almacenamiento local mediante archivos JSON para simplificar el proyecto y facilitar el aprendizaje.

---

## Funcionalidades Implementadas

- Crear clientes
- Consultar lista de clientes
- Crear rutinas
- Asignar rutinas a clientes
- Registrar progreso
- Consultar progreso de clientes

---

## Flujo de Trabajo del Proyecto

El desarrollo del proyecto se realiza utilizando prácticas modernas de ingeniería de software:

- Feature Branch Workflow
- Pull Requests documentados
- Conventional Commits
- Versionado mediante Tags
- Integración Continua (CI)
- Continuous Delivery académico mediante Releases automáticos

---

## Pipeline CI/CD

El proyecto cuenta con un pipeline automatizado mediante GitHub Actions que realiza:

- Validación de sintaxis Python
- Verificación de imports
- Validación de estructura del proyecto
- Smoke tests básicos de FastAPI
- Validación de archivos JSON
- Generación automática de Releases mediante Tags

---

## Estado del Proyecto

| Rama | Estado | Descripción |
|---|---|---|
| `main` | Estable | Rama principal del proyecto |
| `feature/*` | Desarrollo | Nuevas funcionalidades |
| `chore/*` | Infraestructura | Configuración y automatización |

---

## Estructura General del Proyecto

```text
GLUD-Git/
├── app/
│   ├── data/
│   ├── routes/
│   ├── main.py
│   └── utils.py
├── frontend/
├── .github/workflows/
├── requirements.txt
├── README.md
└── LICENSE
```
---
## Integrantes
- Juan Sebastian Garzon Beltran
- Adrian Felipe Aparicio Chaparro