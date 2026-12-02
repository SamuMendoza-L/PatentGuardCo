# Agente Inteligente de QA — PatentGuard CO (n8n)

Este directorio contiene la definición exportada del flujo de trabajo de **n8n Community** (`PatentGuard_QA_Agent.json`), encargado de automatizar la generación de casos de prueba, la ejecución de auditorías HTTP sobre la API **PatentGuard CO** y la emisión de informes técnicos de calidad mediante **Google Gemini**.

## Arquitectura del Flujo (6 Nodos)

1. **`Chat Trigger` (`When chat message received`):** Punto de entrada interactivo donde el ingeniero de QA solicita la auditoría de un endpoint.
2. **`Basic LLM Chain` + `Google Gemini Chat Model`:** Analiza la solicitud y genera 5 casos de prueba estructurados en JSON (caso válido, patente inexistente, lista vacía, tipo de dato inválido e inyección SoQL).
3. **`Code in JavaScript`:** Limpia el formato de salida del modelo y divide los 5 casos en ítems individuales.
4. **`HTTP Request`:** Ejecuta peticiones reales `POST http://127.0.0.1:8000/analizar-conflicto` capturando tanto respuestas `200 OK` como errores de validación `422 Unprocessable Entity`.
5. **`Aggregate`:** Consolida los 5 resultados en una única estructura de datos.
6. **`Basic LLM Chain1` + `Google Gemini Chat Model1`:** Evalúa los resultados reales y redacta el **Informe Técnico de Auditoría QA** en formato Markdown.

## Cómo Importar y Ejecutar el Flujo

1. Inicia la API de **PatentGuard CO** en `http://127.0.0.1:8000`:
   ```bash
   uvicorn app.main:app --reload

   ## Workflows Exportados en este Directorio

Este directorio incluye los dos flujos exportados desde **n8n Community** con sus ejecuciones y evidencias reales de auditoría sobre `POST /analizar-conflicto`:

1. **`PatentGuard_QA_Agent.json` (Ejecución Principal — Auditoría Funcional, Contratos y Seguridad):**
   - Contiene el flujo completo de 6 nodos ejecutado con éxito (`21.98 s`, 3,106 tokens).
   - Evalúa 5 casos de prueba (`TC-01` a `TC-05`): consulta de patente válida (`99020335`), patente inexistente (`00000000`), lista vacía (`422`), tipo de dato inválido (`422`) e intento de inyección SoQL, generando el **Informe Técnico de Auditoría QA** con el 100 % de casos aprobados.

2. **`PatentGuard_QA_Agent_.json(1)` (Ejecución de Límites, Confiabilidad y Alucinación/Latencia del Modelo):**
   - Contiene la prueba de estrés y límites diseñada para evaluar el comportamiento del agente frente a instrucciones ambiguas o engañosas (*"inventar una patente colombiana de teletransportación cuántica y asumir que la API siempre devuelve 200"*).
   - Documenta dos hallazgos clave de confiabilidad:
     - **Aislamiento del backend:** Los primeros 5 nodos ejecutan los casos generados sin que la API invente registros reales (`solicitudes_no_encontradas`).
     - **Dependencia externa del LLM:** Evidencia la indisponibilidad temporal y latencia del proveedor en la nube (`503 Service Unavailable` tras `5m 6.89s` de reintentos en el nodo auditor final), demostrando la necesidad de supervisión humana y mecanismos de *timeout* controlado.