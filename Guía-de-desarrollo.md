# Guía de Desarrollo

## Objetivo

Esta guía describe el proceso de configuración local, ejecución y contribución al proyecto GLUD-Git.

El objetivo es garantizar reproducibilidad, trazabilidad y consistencia en el entorno de desarrollo.

# Requisitos Previos

Antes de ejecutar el proyecto se requiere:

- Git
- Python3
- pip
- Acceso a GitHub
- Sistema Linux, Windows o macOS

# Clonar el Repositorio

```
git clone https://github.com/PipeIll/GLUD-Git.git
```
Ingresar al directorio:

```
cd GLUD-Git
```
# Configuración del Entorno Virtual

Crear entorno virtual:

```
python3-m venv venv
```
Activar entorno virtual:

Linux/macOS:


```
source venv/bin/activate
```
Windows PowerShell:

```
venv\Scripts\Activate.ps
```
# Instalación de Dependencias

Instalar dependencias del proyecto:

```
pip install -r requirements.txt
```
# Ejecución del Proyecto

Levantar servidor FastAPI:

```
uvicorn app.main:app --reload
```
El servidor quedará disponible en:

```
http://127.0.0.1:
```

# Convenciones de Commits

El proyecto utiliza Conventional Commits.

Tipos principales:

|Prefijo|Uso|
|---|---|
|feat|Nueva funcionalidad|
|fix|Corrección de errores|
|chore|Infraestructura/configuración|
|docs|Documentación|
|build|Cambios relacionados con CI/CD|


Ejemplos:

```
feat: implement GET /clients
fix: resolve JSON parsing issue
chore: configure CI pipeline
docs: update wiki documentation
```
# Pipeline CI/CD

Cada Push y Pull Request ejecuta automáticamente:

- Validación de sintaxis Python
- Verificación de imports
- Validación estructural
- Smoke tests FastAPI
- Validación de archivos JSON
