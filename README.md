# Bot Generador de Entornos Docker

## Descripción
Bot que genera ficheros docker-compose.yml automáticamente
usando IA (Groq + LLaMA) a partir de una descripción en texto.

## Arquitectura
Webhook → n8n → Groq IA → docker-compose.yml generado

## Requisitos
- Docker Desktop instalado
- Cuenta en Groq con API key gratuita

## Cómo arrancar
1. Clona el repositorio
2. Ejecuta: docker compose up -d
3. Abre http://localhost:5678
4. Importa el fichero de n8n-flows/ en n8n
5. Activa el workflow

## Capturas
Ver carpeta /screenshots