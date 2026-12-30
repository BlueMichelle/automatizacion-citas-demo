# Automatización de citas para negocios locales

Sistema de automatización con **n8n** e integración de APIs para negocios que trabajan con citas (clínicas estéticas, peluquerías, talleres...).

Cuando un cliente escribe fuera de horario preguntando precio o si hay hueco, el sistema:

1. **Responde al instante** con la información aprobada por el negocio (precio, duración, horario).
2. **Registra la solicitud** (nombre, teléfono, servicio y día preferido) en Google Sheets como `pendiente_de_confirmar`.
3. **Avisa al equipo** para que confirme el hueco.
4. **Envía el recordatorio** el día antes de la cita.

## Límites por diseño

- No promete huecos que no están confirmados.
- No da consejos personalizados.
- Si la consulta se sale del guion, pasa el caso a una persona.
- Solo usa información que el negocio ha aprobado.

Automatizar no es sustituir a nadie: es que ninguna solicitud se pierda entre WhatsApp, Instagram y el correo mientras el equipo atiende a quien tiene delante.

## Estado

Demo base completada. Demo actual: **Clínica Estética Brisa** (negocio ficticio de Cartagena).

- [x] Workflow n8n: recibir consulta → clasificar intención → responder → registrar en Google Sheets
- [x] Aviso al negocio cuando entra una solicitud
- [x] Recordatorio el día antes de la cita
- [x] Casos raros: mensajes incompletos y preguntas fuera de tema
- [x] Vídeo demo de 2 minutos: [docs/video-demo.mp4](docs/video-demo.mp4)

El aviso al negocio y los casos raros están hechos y probados con 8 casos (ver `examples/pruebas.json`). El workflow de recordatorios está en `workflows/recordatorios.json` y el vídeo demo está disponible en [docs/video-demo.mp4](docs/video-demo.mp4).

## Cómo probarlo

1. Crea una hoja de Google Sheets llamada **Solicitudes** con estas columnas en la primera fila:
   `fecha, canal, nombre, telefono, servicio, dia_preferido, mensaje, intencion, respuesta_sugerida, estado`
2. En n8n: **Workflows → Import from File** y elige `workflows/demo-clinica-brisa.json`.
3. Abre el nodo **Registrar en Google Sheets**, conecta tu cuenta de Google y pega el ID de tu hoja donde dice `PEGA_AQUI_ID_HOJA_GOOGLE`.
4. Ejecuta el workflow y manda una prueba al webhook (ver `examples/pruebas.json`).
5. Comprueba la respuesta devuelta y la fila nueva en la hoja con estado `pendiente_de_confirmar`.

Los precios del workflow son de ejemplo y están marcados como tales: en un cliente real solo entran los que el negocio apruebe.

## Tecnologías

n8n · Make · webhooks · APIs REST · Google Sheets · JavaScript

---

Proyecto de [Michelaine Estefany Fingal](https://github.com/BlueMichelle) — desarrolladora Full Stack
