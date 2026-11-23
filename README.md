# python-kube-app

Aplicación Flask mínima que consulta PostgreSQL y sirve el resultado por HTTP, lista para desplegarse con **Docker Compose** o sobre **Kubernetes**.

[![Python](https://img.shields.io/badge/Python-3-blue)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.3-green)](https://flask.palletsprojects.com)

## Contenido

- [Características](#características)
- [Arquitectura](#arquitectura)
- [Stack](#stack)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Instalación](#instalación)
- [Despliegue](#despliegue)
- [Configuración](#configuración)
- [Tests / CI](#tests--ci)
- [Roadmap](#roadmap)
- [Licencia](#licencia)

## Características

- Endpoint `GET /` que ejecuta una consulta contra PostgreSQL y devuelve el valor obtenido.
- Configuración de la base de datos 100% vía variables de entorno (con defaults locales).
- Despliegue en dos modalidades:
  - **Docker Compose**: aplicación + base de datos en un solo comando.
  - **Kubernetes**: manifiestos para app (`deployment`, `service`), PostgreSQL y `secret`.
- Manejo de errores de conexión a la base de datos (respuesta legible en HTTP).

## Arquitectura

```mermaid
flowchart TD
  U[Usuario / Navegador] -->|GET /| F[Flask 2.3 · puerto 5000]
  F -->|psycopg2| P[(PostgreSQL)]
  F ==> C[Despliegue Dev: Docker Compose]
  F ==> K[Despliegue Prod: Kubernetes]
  K --> S[secret.yaml · credenciales de base]
```

## Stack

| Componente   | Tecnología                                  |
|--------------|---------------------------------------------|
| Backend      | Python 3, Flask 2.3.3                       |
| Base de datos| PostgreSQL (`psycopg2-binary`)              |
| Orquestación | Docker Compose · Kubernetes                 |

## Estructura del repositorio

```
python-kube-app/
├── .env.example                 # Variables POSTGRES_* que consume Compose
├── .github/workflows/ci.yml     # Lint (ruff) + smoke tests
├── app.py                       # App Flask + consulta a PostgreSQL
├── Dockerfile
├── docker-compose.yml           # app + postgres
├── requirements.txt
├── tests/test_smoke.py          # Smoke test del endpoint sin BD
└── k8s/
    ├── deployment.yaml          # Deployment de la app Flask
    ├── service.yaml             # Service de la app
    ├── postgres-deployment.yaml # Deployment de PostgreSQL
    ├── postgres-service.yaml    # Service de PostgreSQL
    └── secret.yaml              # Secret con la contraseña
```

## Instalación

```bash
git clone https://github.com/bi0punk/python-kube-app.git
cd python-kube-app
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

export DB_HOST=localhost DB_NAME=flaskdb DB_USER=flaskuser DB_PASSWORD=flaskpass
python app.py        # http://localhost:5000
```

## Despliegue

**Docker Compose:**

Compose interpola `POSTGRES_DB`, `POSTGRES_USER` y `POSTGRES_PASSWORD` desde un `.env`; sin ese archivo PostgreSQL no arranca:

```bash
cp .env.example .env
docker compose up -d
curl http://localhost:5000
```

**Kubernetes:**

```bash
docker build -t flask-kube-app .
kubectl apply -f k8s/
kubectl port-forward svc/flask-service 5000:5000
curl http://localhost:5000
```

## Configuración

| Variable      | Default     | Descripción                 |
|---------------|-------------|-----------------------------|
| `DB_HOST`     | `localhost` | Host de PostgreSQL          |
| `DB_NAME`     | `flaskdb`   | Nombre de la base de datos  |
| `DB_USER`     | `flaskuser` | Usuario de la base de datos |
| `DB_PASSWORD` | `flaskpass` | Contraseña                  |

`docker-compose.yml` usa además las variables de interacción de Compose (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`), definidas en `.env.example` y enlazadas a las `DB_*` del servicio web.

## Tests / CI

```bash
pip install pytest ruff
pytest -q
ruff check .
```

CI: GitHub Actions (`.github/workflows/ci.yml`) sobre Python 3.12; instala `requirements.txt`, ejecuta ruff y el smoke test.

## Roadmap

- [x] Endpoint `/` con consulta a PostgreSQL
- [x] Manifiestos Kubernetes (app, postgres, secret)
- [ ] Healthchecks de liveness/readiness en Kubernetes
- [ ] Volumen persistente para PostgreSQL
- [x] Pipeline CI básico (lint + smoke tests)
- [ ] Ingress con HTTPS

## Licencia

Sin archivo `LICENSE` declarado en el repositorio.