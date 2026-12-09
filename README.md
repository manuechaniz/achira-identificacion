# Ficha digital de Achira

## Archivos
- `index.html`: ficha web.
- `achira.jpg`: fotografía principal.

## Publicación con GitHub Pages
1. En el repositorio `achira-identificacion`, subir ambos archivos a la raíz (`Add file` > `Upload files`).
2. Guardar con `Commit changes`.
3. Ir a `Settings` > `Pages`.
4. En `Build and deployment`, seleccionar `Deploy from a branch`.
5. Branch: `main`; carpeta: `/ (root)`; pulsar `Save`.
6. Esperar a que GitHub publique el sitio.

URL esperada: https://manuechaniz.github.io/achira-identificacion/

## Cambiar el aviso de estado
En `index.html`, buscar:
`const PET_STATUS = "home";`
- `home` muestra `ESTOY EN CASA`.
- `lost` muestra `ESTOY PERDIDA`.
Guardar el cambio con `Commit changes`. El QR no cambia.

## Cambiar teléfonos
Editar los enlaces `tel:` y el número `phone` de WhatsApp dentro de `index.html`.
WhatsApp debe usar el formato internacional sin `+`, espacios ni guiones.

## Ubicación
El botón pide permiso de geolocalización al navegador y prepara un mensaje de WhatsApp con un enlace de Google Maps. La ubicación no se guarda en el sitio.

## Privacidad
El repositorio y la página son públicos. Los teléfonos y la fotografía incluidos en la ficha serán visibles para cualquiera que acceda a la página. No subir datos sensibles ni domicilios exactos.
