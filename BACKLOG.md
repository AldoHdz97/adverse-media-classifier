# BACKLOG.md — entregables pendientes en orden

> El orden NO cambia. Ideas nuevas se agregan al final en "Ideas", no se hacen hasta que toque.
> Regla de topes: al 50% del tope reviso alcance; al 100% recorto alcance, nunca extiendo plazo.
> `[R]` = recortable si voy atrasado o pasé el 50% del tope. Sin marca = núcleo, no se recorta.
> Detalle de cada día: 2_Dia_por_dia.pdf.

## E1 · Scaffold (tope 6 h) — hito 13 dic
- [ ] Día 3 B: .gitignore, README, NEXT, BACKLOG + prueba sin IA (ver NEXT.md)
- [ ] Día 3 B: repaso de lo que no supe explicar (40) `[R]` si la prueba sin IA salió bien
- [ ] Día 4 A: Claude Academy, llamadas y salidas estructuradas
- [ ] Día 4 B: `/clasificar` con Pydantic + test con mock
- [ ] Viernes: guía oficial AIP-C01 + diagnóstico con set oficial + mis 3 dominios débiles (E8, sin agente)

## E2 · Clasificador de noticias adversas (tope 21 h) — hito 13 dic
**Semana 2**
- [ ] Guía de etiquetado: fraude, sanciones, litigio, sin riesgo, 2 ejemplos c/u
- [ ] Elegir fuente de noticias + script que las junta en CSV (texto, URL, fecha)
- [ ] Etiquetar a mano: meta 200 `[R]` → mínimo 100 si voy atrasado
- [ ] Prompt v0 con salida estructurada; correr en 20 ejemplos y leer salidas
- [ ] Script de eval: 25% de test, accuracy por categoría, costo por noticia
- [ ] Corrida completa → `results/v0.json` + tabla v0 en README
- [ ] Viernes: AIP-C01 dominio más débil + 20 preguntas

**Semana 3**
- [ ] Error analysis: leer cada fallo y anotar por qué
- [ ] Agrupar fallos en 3–5 tipos, implementar la mejora principal
- [ ] Eval v1 vs v0 + test de regresión
- [ ] Prueba sin IA: reescribir métricas de memoria y explicar el clasificador
- [ ] `/clasificar` dentro del contenedor + README final con métricas y costo
- [ ] Notas para case study de E2 (problema, decisiones, números)
- [ ] AI Engineering caps. 1–4 `[R]` → solo cap. 4 (evaluación) si voy atrasado
- [ ] Margen para lo atrasado (40) `[R]`
- [ ] Viernes: AIP-C01 segundo dominio débil + 20 preguntas

## E3 · RAG de normatividad (tope 45 h) — hito 24 ene
- [ ] Parte 1: descargar CFF 69-B, LFPIORPI, guías OFAC; repo `compliance-rag`; extraer texto
- [ ] Chunking por artículo con metadatos + revisar 30 chunks a mano
- [ ] BM25 + endpoint `/buscar` con tests
- [ ] Gold set: meta 100 preguntas `[R]` → mínimo 50 revisadas a mano
- [ ] Embeddings (Postgres + pgvector), métricas hit rate@5 y MRR
- [ ] Híbrido + rerank `[R]` (rerank es lo primero que se va)
- [ ] `/preguntar` con citas; tabla final de métodos; levantar desde cero con Compose
- [ ] RAG como función reutilizable para el agente
- [ ] LLM Zoomcamp módulos y AI Engineering caps. 5–6 `[R]` (leer solo lo que use)

## E4 · Agente con 5 herramientas como servidor MCP (tope 23 h) — hito 7 feb
- [ ] Repo `due-diligence-agent`; reporte JSON con Pydantic
- [ ] buscar_69b, buscar_ofac (fuzzy matching), buscar_denue, buscar_noticias_adversas (E2), consultar_normatividad (E3)
- [ ] Ciclo del agente + trazas; 20 casos de selección de herramientas
- [ ] Exponer como servidor MCP y probar desde Claude
- [ ] CV, GitHub (3 repos fijados), LinkedIn — listos al 7 feb

## E5 · Suite de evals (tope 34 h) — hito 28 feb
- [ ] Lista de 100–150 empresas etiquetadas `[R]` → mínimo 60; correr agente y guardar trazas
- [ ] Métricas: recall de riesgo, precisión, fuentes inventadas
- [ ] Error analysis de 100 trazas `[R]` → mínimo 50; 2 mejoras medidas
- [ ] LLM-as-judge validado contra mis etiquetas
- [ ] GitHub Actions: pytest + subconjunto de evals en cada PR, CI en verde
- [ ] Desde 8 feb: 5 aplicaciones + 3 mensajes por semana (domingo)

## E6 · Deploy en AWS (tope 20 h) — hito 14 mar
- [ ] AWS Budgets (50/80/100%), ECR, Lambda o Fargate, Secrets Manager
- [ ] Health checks, logs en CloudWatch, endpoint público
- [ ] Trazas (Langfuse u OpenTelemetry), panel de costo/latencia `[R]`
- [ ] Demo pública con formulario `[R]`; README final con diagrama y URL

## Después de E6
- [ ] Sem 17: reserva para lo atrasado
- [ ] Sem 19–22: AIP-C01 intensivo + 3 case studies (E2, E3, agente) + video demo `[R]`; examen solo con ≥ 90% en práctica
- [ ] Sem 23–26: entrevistas, 8–10 aplicaciones por semana, 1 mock por semana

## Ideas (no se hacen hasta que toque)
- 
