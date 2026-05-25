# 🤖 Olympus Analytics - AI Agent Orchestration (n8n & Gemini)

Este repositorio contiene la arquitectura de orquestación lógica e Inteligencia Artificial Generativa del proyecto Olympus Analytics, montada sobre **n8n** corriendo bajo contenedores virtuales **Docker**.

## 🗺️ Flujo de Trabajo del Agente Avanzado
El sistema implementa un asistente inteligente estructurado en la arquitectura de agentes con memoria de n8n:
1. **Trigger:** Captura la consulta de texto plano del usuario a través de un chat (Ej: `esp tennis` o `USA Basketball`).
2. **Tratamiento del Dato:** El flujo intercepta la petición y aplica funciones de JavaScript (`.split()` y `.toUpperCase()`) para limpiar el texto y formatearlo de forma estricta a mayúsculas antes de ser procesado por el backend, evitando fallos de coincidencia de caracteres en base de datos.
3. **Agente Inteligente con Herramientas (Tools):** Un nodo avanzado de Agente de IA decide autónomamente invocar la herramienta `Formateador_de_Informes`.
4. **Consumo de API:** La herramienta lanza una petición HTTP POST hacia el backend alojado en Render, disparando el cálculo del XGBoost sobre Snowflake.
5. **Capa LLM (Google Gemini):** El JSON de respuesta con las probabilidades físicas analíticas es devuelto al agente. El modelo `gemini-1.5-flash` toma estos porcentajes verídicos y redacta una crónica periodística deportiva y motivadora en tiempo real, sin alucinaciones.

## 🚀 Despliegue del Entorno Local con Docker
Para ejecutar n8n de forma aislada en tu máquina local sin alterar las dependencias del sistema operativo:

1. Arrancar el contenedor oficial de n8n mapeando el puerto y persistiendo los datos en un volumen local:
   ```bash
   docker run -d --name n8n_olympus -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n:latest
   ```
2. Acceder al panel desde tu navegador: http://localhost:5678.
3. Importar el archivo olympus_agent_workflow.json disponible en este repositorio desde el menú superior derecho utilizando la opción Import from JSON.
4. Introducir la API Key gratuita generada en Google AI Studio dentro de las credenciales del nodo de Gemini.
