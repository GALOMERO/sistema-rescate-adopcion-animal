# Huellas de Esperanza — Diseño adaptable

Actividad 6: integración y ampliación de la biblioteca UI reutilizable desarrollada sobre las tres páginas HTML5 originales del Sistema de Control de Rescate y Adopción Animal. No utiliza frameworks ni JavaScript.

## Archivos

- `index.html`: inicio y demostración de la biblioteca (paleta, botones, formularios, tarjetas y badges).
- `reportar.html`: formulario original con estilos compartidos y validación HTML5.
- `rescates.html`: tabla original de tres registros ficticios con badges y desplazamiento horizontal en pantallas estrechas.
- `style.css`: variables, modelo de cajas, componentes y media queries.

Abrir `index.html` en un navegador. Las tres páginas están enlazadas entre sí. El prototipo no almacena datos ni envía notificaciones. Utilizar exclusivamente datos de prueba.

## Variables CSS

| Variable | Valor | Uso |
| --- | --- | --- |
| `--color-primary` | `#176b57` | Acciones principales |
| `--color-secondary` | `#344c66` | Acciones secundarias |
| `--color-success` | `#237344` | Éxito |
| `--color-error` | `#ad293c` | Peligro y error |
| `--color-warning` | `#875100` | Advertencia |

## Uso de componentes

Enlazar la hoja común en el `head`:

```html
<link rel="stylesheet" href="style.css">
```

Botones (la clase base evita repetir estilos):

```html
<button class="btn btn-primary" type="submit">Enviar</button>
<a class="btn btn-secondary" href="rescates.html">Consultar</a>
<button class="btn btn-danger" type="reset">Limpiar</button>
```

Formulario con etiquetas asociadas:

```html
<label for="animal">Animal</label>
<input class="form-control" id="animal" name="animal" required>
<label for="urgencia">Urgencia</label>
<select class="form-control" id="urgencia" name="urgencia" required>
  <option value="" disabled selected>Seleccione</option>
  <option value="alta">Alta</option>
  <option value="media">Media</option>
  <option value="baja">Baja</option>
</select>
```

Tarjetas y badges:

```html
<article class="card animal-card">
  <h3>Luna</h3>
  <p>Portoviejo</p>
  <span class="badge badge-high">Alta</span>
</article>
<span class="badge badge-medium">Media</span>
<span class="badge badge-low">Baja</span>
```

## Accesibilidad y diseño adaptable

Los controles tienen etiquetas, estados de foco visibles, áreas de interacción amplias y textos que acompañan el color de urgencia. Las media queries de 1024 y 600 px reorganizan el layout, las tarjetas, el formulario y la navegación. La tabla se desplaza en su propio contenedor. Se respeta la preferencia de movimiento reducido.

## Control de versiones

Trabajar desde `develop`, crear `feature/responsive-layout`, registrar cambios en commits descriptivos y publicar la rama mediante `git push`. Conservar las capturas de la terminal y las pruebas de escritorio y móvil en DevTools.

## Layout responsive

- Escritorio (>1024 px): paneles principales y secundarios en Grid, navegación Flexbox, cuatro indicadores y tres tarjetas de animales por fila.
- Tablet (601–1024 px): paneles en una columna, indicadores y tarjetas en dos columnas.
- Móvil (hasta 600 px): tarjetas, formulario y navegación apilados; botones de acción a ancho completo.
- La tabla conserva su estructura semántica y el desplazamiento horizontal se limita al contenedor. Las tarjetas de consulta permiten leer los casos sin desplazarse lateralmente.
- Pruebas manuales: abrir `index.html`, `reportar.html` y `rescates.html`; presionar F12 y Ctrl+Shift+M, comprobar 1440, 768 y 390 px, navegación, foco y validación.
