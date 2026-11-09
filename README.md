# TiendaVirtual — Template ecommerce

Template de tienda de productos variados con 17 páginas HTML existentes.

## Alcance

Incluye catálogo, detalle, envío, pago, perfil y edición de datos. El JavaScript compartido controla el menú; las pantallas representan un flujo de compra con contenido de ejemplo.

Los precios, contactos y datos de cliente son ejemplos para personalizar. La presencia de un formulario o botón no garantiza una integración con servicios externos.

## Tecnologías y estructura

- HTML para las páginas.
- Tailwind CSS mediante CDN; no requiere compilar estilos para la vista previa.
- Estilos y configuración visual incluidos en los propios HTML.
- JavaScript local: `main.js`.
- Fuentes, iconos o imágenes externas según cada pantalla; se necesita conexión para cargar esos recursos.

## Vista previa local

Desde esta carpeta, inicia un servidor estático. Por ejemplo, con Node.js y npm disponibles:

```sh
npx --yes http-server . -p 8000
```

Abre [la pantalla inicial](http://localhost:8000/index.html) en el navegador. No hay un package.json ni un paso de build propio del template.

La navegación existente usa el prefijo absoluto `/template-ecommerce-tiendavirtual/`. La URL anterior permite inspeccionar la pantalla inicial; para recorrer los enlaces sin modificarlos, configura tu servidor o sitio contenedor para servir esta carpeta bajo ese prefijo. Las rutas de los archivos se conservan tal como están.

## Páginas incluidas

Las rutas son relativas a esta carpeta.

| Archivo | Título de la pantalla |
| --- | --- |
| `carrito/index.html` | TiendaVirtual |
| `confirmacion/index.html` | TiendaVirtual |
| `contacto/index.html` | TiendaVirtual |
| `detalle-producto/index.html` | TiendaVirtual |
| `editar/index.html` | TiendaVirtual |
| `envio/index.html` | TiendaVirtual |
| `index.html` | TiendaVirtual |
| `login/index.html` | TiendaVirtual |
| `nosotros/index.html` | TiendaVirtual |
| `pago/index.html` | TiendaVirtual |
| `pedido/index.html` | TiendaVirtual |
| `perfil/index.html` | TiendaVirtual |
| `politicas/index.html` | TiendaVirtual |
| `productos/index.html` | TiendaVirtual |
| `recuperar/index.html` | TiendaVirtual |
| `registro/index.html` | TiendaVirtual |
| `terminos/index.html` | TiendaVirtual |

## Personalización

- Edita los textos, contactos e imágenes en los HTML.
- Ajusta la configuración de Tailwind y los bloques de estilos de cada HTML.
- Los importes del template están presentados en CLP. Mantén el formato sin decimales y los contactos de ejemplo para Chile al personalizarlo.
- Comprueba los cambios en móvil, tablet y escritorio.

## Integración

Antes de usar el template en una tienda operativa, conecta los servicios que correspondan: catálogo, inventario, autenticación, pedidos, pagos y contacto. Revisa las rutas y sustituye el contenido de muestra y los textos legales por los del negocio.
