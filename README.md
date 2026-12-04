# ABC en casa · sitio web

Sitio estático en HTML, CSS y JavaScript, sin dependencias. Para verlo, abre `index.html` en el navegador.

## Estructura

```
index.html            Página principal (servicios, horarios, planes, evidencias, contacto)
acceso.html           Área de familias: compra por WhatsApp e ingreso con código
css/styles.css        Estilos, con los colores y fuentes del manual de marca
js/config.js          Datos editables: WhatsApp, Instagram, planes, precios y evidencias
js/main.js            Menú, galería con filtros, formulario a WhatsApp
js/acceso.js          Lógica del área de familias (ingreso con código)
js/codigos.js         Códigos de acceso vendidos (solo su hash)
herramientas/         Generador de códigos (uso interno)
assets/img/           Logo (png transparente, versión blanca, original) y favicon
marca/                Manual de marca y manual de uso del logo
```

## Qué editar primero

1. `js/config.js`: número de WhatsApp, usuario de Instagram, precios reales de los planes.
2. Evidencias: guarda fotos en `assets/img/evidencias/` y añade `foto: "assets/img/evidencias/archivo.jpg"` a cada evidencia en `config.js`. Solo fotos con autorización de las familias.
3. Testimonios y horarios exactos en `index.html`.

## Venta de planes: WhatsApp + código

1. La familia pulsa **Comprar por WhatsApp** en un plan y te escribe con el plan elegido.
2. Cuando confirmes el pago, abre `herramientas/generar-codigo.html` en tu computador, elige plan y fecha de vencimiento y pulsa **Generar código**.
3. Envía a la familia el mensaje con su código (botón "Copiar mensaje").
4. Copia la línea que te da la herramienta y pégala en `js/codigos.js`, dentro de los corchetes. Vuelve a subir ese archivo a la web.
5. La familia entra en `acceso.html` con su código y ve sus actividades hasta la fecha de vencimiento.

Notas:
- En `codigos.js` solo se guarda la huella (hash) de cada código, así que no se pueden leer los códigos desde la web.
- Borra la línea del código de prueba `ABC-DEMO` antes de empezar a vender.
- Al no tener servidor, es una barrera sencilla: un código se puede compartir y alguien con conocimientos técnicos podría ver las actividades en el código fuente. Si el negocio crece, se puede pasar a Supabase + pasarela de pago sin rehacer el diseño.
- `herramientas/` es para uso interno: no hace falta subirla a la web.

## Administración (simulación)

`admin.html` es el panel de Mariana Giraldo. Por ahora es una **simulación**:

- **Ingreso:** el botón "Enviar código a mi WhatsApp" crea un código de 6 dígitos y lo muestra en pantalla como si fuera el mensaje de WhatsApp.
- **Horario semanal:** 5 niños de ejemplo con sesiones de 1 a 4 horas, de lunes a sábado. Se pueden agregar o quitar sesiones.
- **Ganancias:** tabla tipo Excel por niño (horas, valor programado, ganado y pendiente) y totales de la semana. Tarifa: $25.000/h de mañana o de día y $30.000/h de noche (desde las 6:00 p. m.). Se puede copiar a Excel o descargar en CSV.
- **Confirmar servicio:** se llena el formulario (niño, día, hora y horas trabajadas), el servicio se suma al total en el momento y se arma el mensaje para enviarlo por WhatsApp.
- Los datos se guardan solo en el navegador donde se usa.

Para que funcione de verdad hace falta un servidor:
1. Enviar el código al WhatsApp de Mariana de forma automática (API de WhatsApp Business o un servicio como Twilio).
2. Una base de datos compartida (por ejemplo Supabase) para que horarios y confirmaciones se vean desde cualquier celular o computador.
3. Si se quiere que las confirmaciones **escritas en WhatsApp** se carguen solas en la página, se necesita un bot de WhatsApp que las reciba. Lo más sencillo es confirmar desde la página, que es lo que hace la simulación.
