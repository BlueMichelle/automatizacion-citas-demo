# Yolmis Corpore Balance — versión adaptada

Adaptación del sistema para **Yolmis Corpore Balance**: masaje premium a domicilio en villas y residencias privadas de La Manga Club, Mar Menor y Cartagena, orientado a golfistas y propietarios de segunda residencia. Atiende en español e inglés y capta clientes por Instagram, Wallapop y Milanuncios, con reserva por WhatsApp.

## Qué cambia respecto a la demo

- **Bilingüe ES/EN:** detecta el idioma del mensaje y responde en el mismo idioma, clave para su clientela internacional.
- **Servicios reales:** masaje terapéutico, tejido profundo, deportivo/recuperación y relajante.
- **Zonas reales:** La Manga Club, La Manga, Los Belones, Cabo de Palos, Cartagena y alrededores.
- **Canal registrado:** cada solicitud guarda de dónde vino (Instagram, Wallapop, Milanuncios o WhatsApp) para saber qué anuncio trae clientes.
- **Sin precios inventados:** como no constan precios públicos confirmados, el sistema no promete precio; lo confirma Yolmis según tipo de sesión y duración.

## Límites

No promete disponibilidad, no da consejos personalizados de salud y pasa cambios/cancelaciones a Yolmis en persona. Toda solicitud queda `pendiente_de_confirmar` hasta que ella la confirma.

## Cómo importarlo

Igual que la demo principal: hoja **Solicitudes** en Google Sheets, importar `workflow-yolmis.json` en n8n y conectar la hoja en el nodo **Registrar en Google Sheets**.
