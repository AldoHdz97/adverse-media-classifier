# adverse-media-classifier

Clasificador de noticias adversas (fraude, sanciones, litigio, sin riesgo) para due diligence de empresas (KYC/KYB).

**Estado actual:** scaffold (E1). Hay una API con FastAPI que solo expone `/health`. El clasificador (`/clasificar`) todavía no existe.

## Requisitos
- [uv](https://docs.astral.sh/uv/)
- Docker (opcional, para correrlo en contenedor)

## Correr local
```bash
uv sync
uv run uvicorn main:app --reload
```
Abre http://localhost:8000/health y http://localhost:8000/docs

## Correr con Docker
```bash
docker build --tag adverse-media .
docker run --rm --publish 8000:8000 adverse-media
```
Mismas URLs: `/health` y `/docs`.

## Tests
```bash
uv run pytest
```

## Endpoints
| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/health` | Confirma que la API está viva |
| GET | `/docs` | Documentación interactiva (la genera FastAPI) |

## Estructura
- `main.py`: la API (FastAPI)
- `tests/`: tests con pytest
- `Dockerfile` / `.dockerignore`: imagen con uv
- `NEXT.md`: lo que toca ahora · `BACKLOG.md`: entregables pendientes
