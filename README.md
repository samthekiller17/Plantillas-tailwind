# Plantillas con Tailwind CSS v3

Material de estudio, creado con ayuda de IA, para repasar maquetación **sin JavaScript propio**.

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

## Las plantillas

| Carpeta | Para qué sirve | Clave |
|---|---|---|
| `01-menu-movil` | Menú responsive | `<details>`, `md:hidden` |
| `02-hero-formulario` | Portada y correo | `bg-hero`, `peer` |
| `03-dos-columnas-tarjetas` | Texto y tarjetas | `lg:grid-cols-2` |
| `04-faq-boletin` | Preguntas y suscripción | `group-open:` |
| `05-carrusel` | Carrusel manual | `snap-x`, `snap-start` |
| `06-precios-footer` | Planes y pie | `lg:grid-cols-3` |
| `07-tarjeta-producto` | Producto | `aspect-square` |
| `08-receta-tabla` | Listas y tabla | `list-disc`, `marker:` |
| `09-bento-grid` | Bloques desiguales | `col-span`, `row-span` |
| `10-registro-validacion` | Formulario | `[&:user-invalid]:` |
| `11-modal-target` | Ventana emergente | `target:` |
| `12-pestanas-radio` | Pestañas | `peer-checked/a:` |
| `13-dashboard-areas` | Panel | `[grid-area:...]` |
| `14-carrusel-automatico` | Carrusel que pasa solo | `animate-slide` |
| `15-cinta-infinita` | Desplazamiento continuo | `animate-marquee` |
| `16-entrada-y-loader` | Aparición y carga | `animate-fade-up`, `animate-spin` |
| `17-tarjeta-giratoria` | Giro 3D | `rotateY` |

## Antes de reutilizar

- Son ejemplos cortos, no soluciones completas.
- Agrega `<meta name="description">` (estas plantillas no lo traen).
- Comprueba 320, 768 y 1024 px, y navega con Tab.
- El modal no atrapa el foco ni se cierra con Escape.