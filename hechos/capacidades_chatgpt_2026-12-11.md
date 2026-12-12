# Capacidades verificadas de ChatGPT — 2026-12-11

Fuente detallada: `marcojpad-hash/ChatGPT-migracion/reportes/2026-12-11_INVENTARIO_CAPACIDADES_CHATGPT_SESION.md`.

## Hechos observados en la sesión
- GitHub: conector de lectura/escritura disponible. En `motor-u6-storage`, GitHub reporta permisos `admin=true`, `maintain=true`, `push=true`, `pull=true`; el repositorio sigue privado. El conector no expone una acción para cambiar visibilidad, gestionar secretos/reglas/colaboradores ni despachar manualmente workflows.
- Permisos ChatGPT del plugin GitHub: ajuste específico `Allow all actions`; scopes OAuth aparecen como lista vacía/no registrada, por lo que no se infiere el alcance real a partir de ese campo.
- Sandbox: Python 3.13.5, FFmpeg, Git y Node.js 22.16.0 presentes. No equivalen a acceso a la máquina del usuario ni al runner GitHub Actions. Pipeline CAPCOT completo todavía no probado.
- Automatizaciones: herramientas de gestión disponibles, pero la consulta de esta sesión devolvió cero automatizaciones guardadas. No hay Dot nativo ni agente persistente 24/7 confirmado.
- Canva: acciones de diseño y generación de video aparecen en el catálogo, pero cuenta/recursos no probados; generación de video puede consumir AI limit y no se inició.
- Gmail y Outlook: acciones de correo aparecen en el catálogo; autenticación/cuentas no probadas en esta auditoría.
- No se encontró en esta sesión conector directo para Muse, Grok/Imaginantes, Runway, vidIQ, Notion, Exa, Floot, n8n, DeepSeek Harness, codebase-memory-mcp, YouTube Studio ni Meta Business Suite.

## Consecuencia operativa
ChatGPT puede cubrir coordinación, investigación, documentación, análisis, edición GitHub y ejecución local en sandbox. No está demostrado que pueda reemplazar integralmente a Grok Bot/Imaginantes en montaje oficial, QA audiovisual y publicación CAPCOT. Las capacidades de Muse deben comprobarse desde su propia interfaz y cuenta; no se heredan a esta sesión.

## Estado
CONFIRMADO para las capacidades observadas en esta sesión; LIMITADO o NO_PROBADO para las integraciones y procesos señalados. No inferir disponibilidad en otras sesiones, modelos o cuentas.


## Stack agente-cero-costo — corte documental
- El README de `agente-cero-costo/main` y `conector/ESTADO.md` v7 (2026-11-08) fueron leídos el 2026-12-11.
- El README documenta que Groq gratuito falló para el loop de DeepSeek Harness por límite de 8.000 TPM y error 429 en el segundo llamado; no se había verificado una sesión larga de agente.
- La alternativa Ollama local requería aproximadamente 10 GB de RAM en uso y la VM documentada tenía 7.7 GB. La opción Oracle Always Free se describe en el README, pero no está conectada/verificada en esta sesión.
- Conclusión: el repositorio contiene una arquitectura de agente de bajo costo, pero el corte leído no prueba un reemplazo autónomo funcional de Grok Bot. Revalidar estado actual antes de asignarle producción.
