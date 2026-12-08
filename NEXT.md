# NEXT.md — lo que toca ahora

> Léelo al abrir sesion. Al cerrar (21:30) actualiza "Primer paso de mañana".
> Fuente: Plan maestro + Día por día. Repo: adverse-media-classifier (rama master).

## Estado (8 dic 2026)
- Hecho: Día 1, Día 2 (uv, git, /health, test pytest, CLAUDE.md), Día 3 Bloque A (Dockerfile con uv, .dockerignore, build y run OK).
- Entregable actual: **E1 Scaffold** (tope 6 h). Siguiente: **E2 Clasificador**.
- Voy ~2 semanas atrasado → recorto alcance (ver BACKLOG.md), no extiendo plazos ni cambio el orden.

## Ahora: Día 3 · Bloque B (100 min)
1. [ ] `.gitignore`: revisar el que creó `uv init`; confirmar que ignora `.venv/`, `__pycache__/`, `.pytest_cache/` y **agregar `.env`** (mañana guardo ahí la API key). (10)
2. [ ] `README.md` mínimo: qué es, cómo correr local (`uv run uvicorn main:app --reload`), cómo correr con Docker (`docker build --tag ...` / `docker run --publish 8000:8000 ...`), cómo correr tests (`uv run pytest`). (20)
3. [ ] Copiar este `NEXT.md` y `BACKLOG.md` al repo, leerlos y commit + push. (10)
4. [ ] **Prueba sin IA (20):** explicar en voz alta, sin mirar, cada archivo: `pyproject.toml`, `uv.lock`, `main.py`, `tests/`, `Dockerfile`, `.dockerignore`, `.gitignore`, `CLAUDE.md`, `README.md`, `NEXT.md`, `BACKLOG.md`.
5. [ ] Anotar aquí lo que no supe explicar y repasarlo (40). Si no hubo nada → cerrar temprano.

## Después: Día 4
**Bloque A (100) — aprender, IA solo como tutor**
- [ ] Claude Academy, "Building with the Claude API": primeras llamadas y salidas estructuradas.
- [ ] Crear API key en Console con **límite de gasto bajo**; guardarla en `.env`, nunca en git.

**Bloque B (100) — con el agente**
- [ ] Endpoint `POST /clasificar`: recibe texto de una noticia, llama a la API de Claude y devuelve JSON validado con Pydantic (`categoria`, `confianza`, `evidencia`). Categorías: fraude, sanciones, litigio, sin_riesgo.
- [ ] Test con pytest que **simula** (mock) la respuesta de la API: no gasta tokens ni necesita internet.
- [ ] Pedir al agente el comando que corrió y su salida; explicarme el bloque antes del commit.

## Primer paso de mañana (< 5 min)
- Abrir `.gitignore` y buscar si dice `.env`.

## Reglas para el agente (Claude Code)
- Bloque A: no escribas código por mí; solo explica y pregunta.
- Bloque B: una tarea a la vez, siempre con un test o build que la verifique; muéstrame comando y salida.
- Ideas nuevas → `BACKLOG.md`, no se hacen hoy. Última tarea nueva al agente: 21:05. Corte duro: 21:45.
