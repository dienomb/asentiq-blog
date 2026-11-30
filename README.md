# Asentiq · Qué hace y qué viene

Una página sencilla con las funciones disponibles de Asentiq y las que queremos añadir.

**Web:** [dienomb.github.io/asentiq-blog](https://dienomb.github.io/asentiq-blog/)

## Cambiar el contenido

Edita [index.md](index.md) desde GitHub y guarda el cambio en `main`.
GitHub Pages publicará la página automáticamente.

- **Ya disponible:** solo funciones implementadas y contrastadas con la versión indicada.
- **Lo que viene:** tres líneas generales (ahora, después, más adelante). La página es
  pública: sin decisiones internas, nombres, precios ni enlaces al repositorio privado.
  No prometas una fecha si no está confirmada.
- Cuando una función esté disponible, muévela al primer apartado y actualiza la versión
  y la fecha de la cabecera en [_layouts/default.html](_layouts/default.html).
- **Con cada versión nueva de Asentiq**, actualiza la hoja de ruta: la versión en
  `_layouts/default.html` e `index.md`, los archivos de `como-usar-asentiq.md`, y, si
  cambia la prioridad, las líneas de «Lo que viene».

Usa solo ejemplos ficticios; nunca incluyas datos de clientes.

## Diseño y publicación

El diseño está en [assets/style.css](assets/style.css) y la plantilla en
[_layouts/default.html](_layouts/default.html). La página se adapta a móvil, no necesita
JavaScript y no carga fuentes ni servicios externos.

GitHub Pages publica desde la raíz de `main` con Jekyll. No hay dependencias que instalar
ni servicios de pago. El repositorio del producto Asentiq sigue siendo independiente.
