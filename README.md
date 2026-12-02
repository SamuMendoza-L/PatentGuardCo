# Patentes en disputa API

API FastAPI para evaluar la integridad de evidencia técnica asociada a disputas de autoría de patentes.

## Instalación

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Configura `GEMINI_API_KEY` en `.env` y ejecuta la aplicación:

```bash
uvicorn app.main:app --reload
```

La documentación interactiva estará disponible en `/docs`. Ejecuta las pruebas con `pytest`.

# PatentGuard CO — API de Integridad de Patentes en Disputa

API desarrollada con **FastAPI** para evaluar la integridad de evidencia técnica asociada a disputas de autoría de patentes en Colombia. El sistema consulta registros oficiales en tiempo real desde **Datos Abiertos Colombia (`datos.gov.co`)**, ejecuta validaciones deterministas mediante un motor de reglas (**JEV**) y realiza un análisis cualitativo ético utilizando **Google Gemini API**.

Adicionalmente, el repositorio integra un **Agente Inteligente de Aseguramiento de Calidad (QA)** construido en **n8n Community** capaz de generar casos de prueba dinámicos, auditar contratos HTTP/Pydantic, probar vectores de seguridad (inyección SoQL) y emitir reportes técnicos automatizados.

---

## Arquitectura del Sistema

1. **Backend (`app/`):**
   - `POST /analizar-conflicto`: Recibe solicitudes de patente, descripción del conflicto e inventores reclamantes; valida contratos con Pydantic, consulta el recurso oficial de la SIC en `datos.gov.co`, evalúa reglas deterministas JEV y solicita dictamen cualitativo a Gemini con degradación elegante (*fallback* determinista si un proveedor externo no está disponible).
   - `GET /health`: Verificación de estado operativo del servicio.
2. **Suite de Pruebas Automatizadas (`tests/`):**
   - 28 pruebas unitarias y de integración ejecutadas con `pytest` (validación de esquemas, seguridad, manejo de errores upstream, caché y contratos de salida).
3. **Agente Inteligente de QA (`n8n/PatentGuard_QA_Agent.json`):**
   - Orquestación local de 6 nodos en **n8n** (`Chat Trigger` → `Basic LLM Chain` → `Code in JavaScript` → `HTTP Request` → `Aggregate` → `Basic LLM Chain1`) impulsada por Gemini para auditar el endpoint en tiempo real.

---

## Instalación y Ejecución Local

1. **Clonar el repositorio y crear el entorno virtual:**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env