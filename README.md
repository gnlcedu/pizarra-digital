# Pizarra Digital

Pizarra digital para el aula que se controla desde otro dispositivo (celular o tableta). Funciona en el navegador, sin instalar nada y sin cuentas.

## Cómo usarla

1. Abre la pizarra en la computadora conectada al proyector o TV.
2. Pulsa **Conectar** y escanea el código QR con el celular (o abre la pizarra en el celular y escribe el código de 5 letras).
3. Todo lo que dibujes, importes o cambies en un dispositivo aparece al instante en el otro.

## Funciones

- **Escritura y dibujo:** lápiz, resaltador, borrador, texto, línea, flecha, rectángulo y círculo; 8 colores + selector libre; 4 grosores.
- **Editar texto:** con Mover (V) selecciona un texto o cuadro y cambia su color o tamaño con la paleta, con A−/A+ o arrastrando la esquina naranja; doble clic o *Editar texto* para cambiar lo escrito.
- **Cuadro de texto (B):** dibuja el cuadro y escribe; el texto se acomoda al ancho y se reduce solo si no cabe. *Llenar cuadro* hace que ocupe todo el espacio, y al cambiar el tamaño del cuadro el texto se reacomoda.
- **Mover y editar:** herramienta de selección para mover trazos; Supr para eliminar; deshacer/rehacer.
- **Fondos:** patrón (liso, cuadrícula, plano cartesiano, renglones, puntos) combinable con cualquier color; las líneas se aclaran solas en fondos oscuros. Se puede aplicar a todas las páginas.
- **Graficador de funciones (f(x)):** escribe `2x + 1`, `x^2 - 4`, `sqrt(x)`, `sin(x)`… y se dibuja sobre el plano cartesiano con su etiqueta (1 cuadro = 1 unidad). Admite multiplicación implícita (`2x`, `3(x+1)`), coma decimal, `^`, `sqrt`, `abs`, `sin`, `cos`, `tan`, `log`, `ln`, `pi`.
- **Instrumentos de geometría:** regla (mover, girar con ajuste cada 15° y trazar líneas rectas junto a su borde), transportador (0–180° en doble escala, movible y giratorio) y compás (mover la punta, ajustar el radio con el lápiz y girar la perilla para trazar arcos o circunferencias). Se sincronizan con el control remoto.
- **Mensajes entre dispositivos:** chat entre la pizarra y los dispositivos conectados, con nombre por dispositivo, mensajes rápidos ("Silencio, por favor", "Tienen 5 minutos"…) y la opción de mostrar el aviso en grande sobre la pizarra.
- **Subtítulos en vivo (voz a texto):** dicta desde el celular o la computadora y lo que dices aparece como subtítulos en la pizarra y en todos los dispositivos. Español o inglés, tres tamaños, arriba o abajo, y transcripción de la clase para copiar o descargar (.txt). Usa el dictado del navegador: Chrome o Edge (computadora o Android) y conexión a internet.
- **Compartir pantalla:** desde una computadora (Chrome, Edge o Firefox) comparte la ventana de PowerPoint, Word, Excel o el navegador. Se ve en vivo a pantalla completa en la pizarra y en los dispositivos conectados (también desde otra laptop, sin cables), sin modificar tus páginas, y puedes anotar encima; los trazos se ajustan a cualquier resolución. **Ver pizarra / Ver pantalla** alterna entre ambas y **Congelar** guarda la imagen actual con sus trazos como página anotable. Los celulares pueden ver y anotar, pero no compartir su pantalla.
- **Vista de presentador:** en el celular, botones grandes de avance, vista previa de la siguiente página, miniaturas de toda la clase y tiempo transcurrido.
- **Presentar documentos:** importa imágenes o PDF (cada página se convierte en una página anotable). Para PowerPoint o Google Slides, expórtalos como PDF.
- **Zoom:** pellizca con dos dedos, Ctrl + rueda del ratón, teclas +/− o los botones de lupa (hasta 600 %). Desplázate con la herramienta mano (M), dos dedos o la rueda; `0` vuelve al 100 %. Ideal para ampliar PDF y diapositivas, que se importan en alta resolución. El zoom se sincroniza con el control remoto.
- **Páginas:** crear, duplicar, eliminar y navegar con vista en miniatura.
- **Herramientas de aula:** puntero láser, temporizador/cronómetro con alarma, selector de estudiantes al azar (sin repetir) y cortina para tapar y descubrir contenido.
- **Modo presentación** y pantalla completa.
- **Exportar:** página actual en PNG o la clase completa en PDF.
- **Respaldo automático** en el navegador de la pizarra principal.

## Atajos

`L` lápiz · `H` resaltador · `E` borrador · `V` mover · `T` texto · `X` láser · `←/→` páginas · `Ctrl+Z / Ctrl+Y` · `P` presentar · `Esc` salir. `Ctrl+V` pega una imagen como página nueva; también se pueden arrastrar archivos.

## Detalles técnicos

- Un solo archivo `index.html`, publicado con GitHub Pages.
- Conexión entre dispositivos por WebRTC ([PeerJS](https://peerjs.com/)). Los datos viajan directo entre dispositivos; ambos necesitan internet. En algunas redes institucionales muy restringidas WebRTC puede bloquearse; en ese caso usa los datos móviles del celular.
- PDF con [pdf.js](https://mozilla.github.io/pdf.js/), exportación con [jsPDF](https://github.com/parallax/jsPDF), QR con qrcodejs.
