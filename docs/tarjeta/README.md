# Tarjetas de MJV

Cuatro modelos para elegir. Todos se ven juntos en `vista-previa.png`.

| Modelo | Frente | Dorso |
|---|---|---|
| `modelo-1-esmalte.pdf` | Azul con la insignia metálica | Blanco, WhatsApp, web, horario y QR |
| `modelo-2-taxi.pdf` | Amarillo con el nombre completo | Gris oscuro, QR, servicios |
| `modelo-3-blanca.pdf` | Blanco con el WhatsApp a la vista | Azul, QR grande "Escaneá y escribinos" |
| `modelo-4-vertical.pdf` | Vertical, gris oscuro con la insignia blanca | Blanco, servicios, horario y QR |

El QR abre el WhatsApp de MJV (`wa.me/5491154959942`).

## Elegido: modelo 1 (Esmalte), con QR de reseñas

Listo para enviar en `imprenta/`, dos opciones (mismo frente, cambia el dorso):

- `MJV-tarjeta-opcion-A-dos-QR.pdf`: dorso con dos QR, uno a WhatsApp y otro para dejar una reseña en Google.
- `MJV-tarjeta-opcion-B-QR-resena.pdf`: dorso con un solo QR, más grande, para la reseña. El WhatsApp va escrito.
- Los `.png` de 300 dpi son lo mismo en imagen, por si la imprenta no acepta PDF.

El QR de reseña abre `https://g.page/r/Cc-ev7ceEuigECE/review`. Los HTML de origen son `modelo-1b-dos-qr.html` y `modelo-1c-qr-resena.html`.

## Qué mandar a la imprenta

El PDF del modelo elegido. Tiene 2 páginas: la 1 es el frente y la 2 el dorso.

Decirle a la imprenta:

- **Tamaño final 9 x 5 cm** (el modelo 4 es 5 x 9, vertical).
- **El archivo ya tiene 3 mm de sangrado** por lado (mide 9,6 x 5,6 cm). Que corten al tamaño final.
- **Impresas de los dos lados, a color (4/4).**
- Papel: ilustración de 300 o 350 g. Con **laminado mate** se ven mejor y duran más en la billetera.
- Cantidad: 500 es lo más común y suele salir casi lo mismo que 250.
- Si la imprenta pide el archivo en CMYK, que lo conviertan ellos: los colores salen de la web y pueden variar un poco en papel.

## Para la verificación de Google

Google pide ver el nombre del negocio impreso en algo real. En el video de verificación, mostrar la tarjeta de cerca y que se lea "MJV Reparaciones Integrales", junto con la herramienta y, si la hay, la camioneta con el logo.

## Cambiar algo

Cada modelo es un `.html` que se puede abrir en el navegador (la línea rosa punteada marca el corte y no se imprime). Después de editar, regenerar el PDF con Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --no-pdf-header-footer \
  --virtual-time-budget=5000 --print-to-pdf="$PWD/modelo-1-esmalte.pdf" "file://$PWD/modelo-1-esmalte.html"
```

Hace falta internet al generar el PDF (las tipografías se bajan de Google Fonts).
