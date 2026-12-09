# Plantillas con Tailwind CSS v3

Material de estudio, creado con ayuda de IA, para repasar maquetación **sin JavaScript propio**.

## Contenido

- [Plantillas con Tailwind CSS v3](#plantillas-con-tailwind-css-v3)
  - [Contenido](#contenido)
  - [Cómo usarlo](#cómo-usarlo)
  - [Cómo funciona Tailwind](#cómo-funciona-tailwind)
  - [Clases más usadas](#clases-más-usadas)
  - [Prefijos](#prefijos)
  - [Índice de plantillas](#índice-de-plantillas)
    - [Menús y navegación](#menús-y-navegación)
    - [Secciones de una landing](#secciones-de-una-landing)
    - [Layouts y componentes](#layouts-y-componentes)
    - [Formularios](#formularios)
    - [Animaciones](#animaciones)
    - [Variadas y más animaciones](#variadas-y-más-animaciones)
  - [Vista previa](#vista-previa)
  - [Antes de reutilizar](#antes-de-reutilizar)

## Cómo usarlo

1. Abre el `index.html` de una carpeta en el navegador (necesita internet).
2. Lee las clases de cada etiqueta.
3. Cambia una clase, recarga y observa.
4. Intenta rehacer el ejemplo de memoria.

## Cómo funciona Tailwind

En lugar de escribir CSS aparte, pones clases pequeñas en el HTML:

```html
<div class="flex gap-4 p-5 bg-surface">
```

Eso significa: Flexbox, separación de 1rem, relleno de 1.25rem y fondo `surface`.

Cada `index.html` tiene dos scripts en el `<head>`:

- El CDN, que carga Tailwind 3.4.17.
- `tailwind.config`, con los colores, el radio `card`, el fondo `hero` y las animaciones. Se repite completo en todas las plantillas.

## Clases más usadas

| Clase | Qué hace |
|---|---|
| `flex`, `grid` | Activan Flexbox o Grid |
| `flex-col`, `flex-wrap` | Columna o salto de línea |
| `items-center`, `justify-between` | Alinean y reparten |
| `grid-cols-3`, `col-span-2` | Tres columnas u ocupar dos |
| `gap-4`, `p-4`, `mt-4` | Separación, relleno y margen superior |
| `w-full`, `max-w-md`, `mx-auto` | Ancho completo, ancho máximo y centrado |
| `text-3xl`, `font-bold` | Tamaño y grosor del texto |
| `rounded-full`, `rounded-card` | Bordes redondeados |
| `hidden`, `sr-only` | Ocultar, u ocultar dejándolo para lectores de pantalla |

## Prefijos

Van antes de la clase y dicen **cuándo** se aplica.

| Prefijo | Se aplica |
|---|---|
| `md:`, `lg:` | Desde 768 px y desde 1024 px |
| `hover:`, `focus-visible:`, `active:` | Al pasar el mouse, enfocar con teclado o presionar |
| `peer-checked:` | Cuando un input hermano anterior está marcado |
| `group-hover:`, `group-open:` | Según el estado de un elemento padre |
| `target:` | Cuando la URL apunta a ese `id` |
| `motion-reduce:` | Si el usuario pide menos movimiento |

Los corchetes permiten valores propios: `[perspective:1000px]`, `basis-[85%]`.

## Índice de plantillas

### Menús y navegación

| Carpeta | Para qué sirve | Clave |
|---|---|---|
| `01-menu-movil` | Menú responsive | `<details>`, `md:hidden` |
| `18-menu-hamburguesa-checkbox` | Menú móvil con checkbox | `peer-checked:block` |
| `19-menu-desplegable` | Submenú | `relative`, `absolute` |
| `20-menu-lateral` | Panel lateral | `-translate-x-full` |
| `21-barra-inferior` | Barra inferior en móvil | `fixed`, `md:static` |
| `33-scroll-suave-header` | Enlaces con header fijo | `sticky`, `scroll-mt-16` |

### Secciones de una landing

| Carpeta | Para qué sirve | Clave |
|---|---|---|
| `02-hero-formulario` | Portada y correo | `bg-hero`, `peer` |
| `03-dos-columnas-tarjetas` | Texto y tarjetas | `lg:grid-cols-2` |
| `04-faq-boletin` | Preguntas y suscripción | `group-open:` |
| `05-carrusel` | Carrusel manual | `snap-x`, `snap-start` |
| `06-precios-footer` | Planes y pie | `lg:grid-cols-3` |
| `23-footer-sticky` | Footer siempre abajo | `flex-1` |
| `32-opiniones-figure` | Opiniones semánticas | `lg:grid-cols-3` |
| `34-acordeon-exclusivo` | Una sola pregunta abierta | `<details name>` |

### Layouts y componentes

| Carpeta | Para qué sirve | Clave |
|---|---|---|
| `07-tarjeta-producto` | Producto | `aspect-square` |
| `08-receta-tabla` | Listas y tabla | `list-disc`, `marker:` |
| `09-bento-grid` | Bloques desiguales | `col-span`, `row-span` |
| `11-modal-target` | Ventana emergente | `target:` |
| `12-pestanas-radio` | Pestañas | `peer-checked/a:` |
| `13-dashboard-areas` | Panel | `[grid-area:...]` |
| `22-grid-autoajustable` | Tarjetas que se acomodan solas | `auto-fit` |
| `31-botones-estados` | Estados de botones | `hover:`, `active:` |

### Formularios

| Carpeta | Para qué sirve | Clave |
|---|---|---|
| `10-registro-validacion` | Formulario | `[&:user-invalid]:` |
| `24-etiqueta-flotante` | Etiqueta que sube al escribir | `peer-placeholder-shown:` |

### Animaciones

| Carpeta | Para qué sirve | Clave |
|---|---|---|
| `14-carrusel-automatico` | Carrusel que pasa solo | `animate-slide` |
| `15-cinta-infinita` | Desplazamiento continuo | `animate-marquee` |
| `16-entrada-y-loader` | Aparición y carga | `animate-fade-up`, `animate-spin` |
| `17-tarjeta-giratoria` | Giro 3D | `rotateY` |
| `40-carrusel-opiniones-infinito` | Opiniones en movimiento continuo | `animate-marquee`, `mask-image` |

### Variadas y más animaciones

| Carpeta | Para qué sirve | Clave |
|---|---|---|
| `25-galeria-overlay` | Galería con texto encima | `group-hover:` |
| `26-linea-de-tiempo` | Pasos en orden | `before:` |
| `27-tema-claro-oscuro` | Cambio de tema | `has-[:checked]:` |
| `28-hero-dividido` | Portada en dos columnas | `md:grid-cols-2` |
| `29-estadisticas-progreso` | Barras de progreso | `accent-accent` |
| `30-miga-y-paginacion` | Ruta y páginas | `aria-current` |
| `35-aparecer-con-scroll` | Aparición al bajar | `<style>` con `animation-timeline` |
| `36-maquina-de-escribir` | Texto que se escribe | `animate-typing` |
| `37-boton-pulso` | Botón que late | `animate-ring` |
| `38-skeleton-carga` | Marcador de carga | `animate-shine` |
| `39-hamburguesa-a-x` | Icono que se transforma | `peer-checked:rotate-45` |

## Vista previa

Así se ve cada plantilla en escritorio (1280 × 800).

<table>
<tr>
<td width="50%" align="center"><a href="01-menu-movil/index.html"><img src="capturas/01-menu-movil.png" alt="Captura de la plantilla 01-menu-movil" width="100%"></a><br><code>01-menu-movil</code></td>
<td width="50%" align="center"><a href="02-hero-formulario/index.html"><img src="capturas/02-hero-formulario.png" alt="Captura de la plantilla 02-hero-formulario" width="100%"></a><br><code>02-hero-formulario</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="03-dos-columnas-tarjetas/index.html"><img src="capturas/03-dos-columnas-tarjetas.png" alt="Captura de la plantilla 03-dos-columnas-tarjetas" width="100%"></a><br><code>03-dos-columnas-tarjetas</code></td>
<td width="50%" align="center"><a href="04-faq-boletin/index.html"><img src="capturas/04-faq-boletin.png" alt="Captura de la plantilla 04-faq-boletin" width="100%"></a><br><code>04-faq-boletin</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="05-carrusel/index.html"><img src="capturas/05-carrusel.png" alt="Captura de la plantilla 05-carrusel" width="100%"></a><br><code>05-carrusel</code></td>
<td width="50%" align="center"><a href="06-precios-footer/index.html"><img src="capturas/06-precios-footer.png" alt="Captura de la plantilla 06-precios-footer" width="100%"></a><br><code>06-precios-footer</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="07-tarjeta-producto/index.html"><img src="capturas/07-tarjeta-producto.png" alt="Captura de la plantilla 07-tarjeta-producto" width="100%"></a><br><code>07-tarjeta-producto</code></td>
<td width="50%" align="center"><a href="08-receta-tabla/index.html"><img src="capturas/08-receta-tabla.png" alt="Captura de la plantilla 08-receta-tabla" width="100%"></a><br><code>08-receta-tabla</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="09-bento-grid/index.html"><img src="capturas/09-bento-grid.png" alt="Captura de la plantilla 09-bento-grid" width="100%"></a><br><code>09-bento-grid</code></td>
<td width="50%" align="center"><a href="10-registro-validacion/index.html"><img src="capturas/10-registro-validacion.png" alt="Captura de la plantilla 10-registro-validacion" width="100%"></a><br><code>10-registro-validacion</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="11-modal-target/index.html"><img src="capturas/11-modal-target.png" alt="Captura de la plantilla 11-modal-target" width="100%"></a><br><code>11-modal-target</code></td>
<td width="50%" align="center"><a href="12-pestanas-radio/index.html"><img src="capturas/12-pestanas-radio.png" alt="Captura de la plantilla 12-pestanas-radio" width="100%"></a><br><code>12-pestanas-radio</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="13-dashboard-areas/index.html"><img src="capturas/13-dashboard-areas.png" alt="Captura de la plantilla 13-dashboard-areas" width="100%"></a><br><code>13-dashboard-areas</code></td>
<td width="50%" align="center"><a href="14-carrusel-automatico/index.html"><img src="capturas/14-carrusel-automatico.png" alt="Captura de la plantilla 14-carrusel-automatico" width="100%"></a><br><code>14-carrusel-automatico</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="15-cinta-infinita/index.html"><img src="capturas/15-cinta-infinita.png" alt="Captura de la plantilla 15-cinta-infinita" width="100%"></a><br><code>15-cinta-infinita</code></td>
<td width="50%" align="center"><a href="16-entrada-y-loader/index.html"><img src="capturas/16-entrada-y-loader.png" alt="Captura de la plantilla 16-entrada-y-loader" width="100%"></a><br><code>16-entrada-y-loader</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="17-tarjeta-giratoria/index.html"><img src="capturas/17-tarjeta-giratoria.png" alt="Captura de la plantilla 17-tarjeta-giratoria" width="100%"></a><br><code>17-tarjeta-giratoria</code></td>
<td width="50%" align="center"><a href="18-menu-hamburguesa-checkbox/index.html"><img src="capturas/18-menu-hamburguesa-checkbox.png" alt="Captura de la plantilla 18-menu-hamburguesa-checkbox" width="100%"></a><br><code>18-menu-hamburguesa-checkbox</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="19-menu-desplegable/index.html"><img src="capturas/19-menu-desplegable.png" alt="Captura de la plantilla 19-menu-desplegable" width="100%"></a><br><code>19-menu-desplegable</code></td>
<td width="50%" align="center"><a href="20-menu-lateral/index.html"><img src="capturas/20-menu-lateral.png" alt="Captura de la plantilla 20-menu-lateral" width="100%"></a><br><code>20-menu-lateral</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="21-barra-inferior/index.html"><img src="capturas/21-barra-inferior.png" alt="Captura de la plantilla 21-barra-inferior" width="100%"></a><br><code>21-barra-inferior</code></td>
<td width="50%" align="center"><a href="22-grid-autoajustable/index.html"><img src="capturas/22-grid-autoajustable.png" alt="Captura de la plantilla 22-grid-autoajustable" width="100%"></a><br><code>22-grid-autoajustable</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="23-footer-sticky/index.html"><img src="capturas/23-footer-sticky.png" alt="Captura de la plantilla 23-footer-sticky" width="100%"></a><br><code>23-footer-sticky</code></td>
<td width="50%" align="center"><a href="24-etiqueta-flotante/index.html"><img src="capturas/24-etiqueta-flotante.png" alt="Captura de la plantilla 24-etiqueta-flotante" width="100%"></a><br><code>24-etiqueta-flotante</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="25-galeria-overlay/index.html"><img src="capturas/25-galeria-overlay.png" alt="Captura de la plantilla 25-galeria-overlay" width="100%"></a><br><code>25-galeria-overlay</code></td>
<td width="50%" align="center"><a href="26-linea-de-tiempo/index.html"><img src="capturas/26-linea-de-tiempo.png" alt="Captura de la plantilla 26-linea-de-tiempo" width="100%"></a><br><code>26-linea-de-tiempo</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="27-tema-claro-oscuro/index.html"><img src="capturas/27-tema-claro-oscuro.png" alt="Captura de la plantilla 27-tema-claro-oscuro" width="100%"></a><br><code>27-tema-claro-oscuro</code></td>
<td width="50%" align="center"><a href="28-hero-dividido/index.html"><img src="capturas/28-hero-dividido.png" alt="Captura de la plantilla 28-hero-dividido" width="100%"></a><br><code>28-hero-dividido</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="29-estadisticas-progreso/index.html"><img src="capturas/29-estadisticas-progreso.png" alt="Captura de la plantilla 29-estadisticas-progreso" width="100%"></a><br><code>29-estadisticas-progreso</code></td>
<td width="50%" align="center"><a href="30-miga-y-paginacion/index.html"><img src="capturas/30-miga-y-paginacion.png" alt="Captura de la plantilla 30-miga-y-paginacion" width="100%"></a><br><code>30-miga-y-paginacion</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="31-botones-estados/index.html"><img src="capturas/31-botones-estados.png" alt="Captura de la plantilla 31-botones-estados" width="100%"></a><br><code>31-botones-estados</code></td>
<td width="50%" align="center"><a href="32-opiniones-figure/index.html"><img src="capturas/32-opiniones-figure.png" alt="Captura de la plantilla 32-opiniones-figure" width="100%"></a><br><code>32-opiniones-figure</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="33-scroll-suave-header/index.html"><img src="capturas/33-scroll-suave-header.png" alt="Captura de la plantilla 33-scroll-suave-header" width="100%"></a><br><code>33-scroll-suave-header</code></td>
<td width="50%" align="center"><a href="34-acordeon-exclusivo/index.html"><img src="capturas/34-acordeon-exclusivo.png" alt="Captura de la plantilla 34-acordeon-exclusivo" width="100%"></a><br><code>34-acordeon-exclusivo</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="35-aparecer-con-scroll/index.html"><img src="capturas/35-aparecer-con-scroll.png" alt="Captura de la plantilla 35-aparecer-con-scroll" width="100%"></a><br><code>35-aparecer-con-scroll</code></td>
<td width="50%" align="center"><a href="36-maquina-de-escribir/index.html"><img src="capturas/36-maquina-de-escribir.png" alt="Captura de la plantilla 36-maquina-de-escribir" width="100%"></a><br><code>36-maquina-de-escribir</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="37-boton-pulso/index.html"><img src="capturas/37-boton-pulso.png" alt="Captura de la plantilla 37-boton-pulso" width="100%"></a><br><code>37-boton-pulso</code></td>
<td width="50%" align="center"><a href="38-skeleton-carga/index.html"><img src="capturas/38-skeleton-carga.png" alt="Captura de la plantilla 38-skeleton-carga" width="100%"></a><br><code>38-skeleton-carga</code></td>
</tr>
<tr>
<td width="50%" align="center"><a href="39-hamburguesa-a-x/index.html"><img src="capturas/39-hamburguesa-a-x.png" alt="Captura de la plantilla 39-hamburguesa-a-x" width="100%"></a><br><code>39-hamburguesa-a-x</code></td>
<td width="50%" align="center"><a href="40-carrusel-opiniones-infinito/index.html"><img src="capturas/40-carrusel-opiniones-infinito.png" alt="Captura de la plantilla 40-carrusel-opiniones-infinito" width="100%"></a><br><code>40-carrusel-opiniones-infinito</code></td>
</tr>
</table>

## Antes de reutilizar

- Son ejemplos cortos, no soluciones completas.
- Agrega `<meta name="description">` (estas plantillas no lo traen).
- Comprueba 320, 768 y 1024 px, y navega con Tab.
- El modal no atrapa el foco ni se cierra con Escape.