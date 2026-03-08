Tu ejercicio tiene varios aspectos muy destacables: el video dentro de `<figure>/<figcaption>`, el uso de elementos `<time>` en el footer con el atributo `datetime`, la presencia de `<main>`, y el CSS con el badge de validación de W3C demuestran que has ido más allá de lo mínimo. Los puntos más importantes a trabajar son la estructura de la tabla (los cafés y tés están en horizontal en lugar de vertical), el uso de `<cite>` en lugar de `<blockquote>`, y la falta de `<header>` y `<ul>/<li>` en la navegación.

## 2. Evaluación por Iteraciones

### Iteración 2: Etiquetas de `<head>` — COMPLETADA (10/10)

- `charset="UTF-8"` ✓
- `meta viewport` ✓
- Título "Urban Toast" ✓
- CSS enlazado ✓

### Iteración 3: Etiquetas de `<body>` — PARCIALMENTE COMPLETADA (6/10)

**Lo que hiciste bien:**

- `<main>` ✓
- `<h1>` "The good breakfast" ✓
- `<p>` introductorio ✓
- `<figure>/<figcaption>` alrededor del video ✓
- `<strong>` en "quality ingredients" ✓

**Puntos a corregir:**

1. **No hay `<header>`.** El `<nav>` está suelto como primer hijo de `<body>`. Envuélvelo en `<header>`:

   ```html
   <header>
     <nav>...</nav>
   </header>
   ```

2. **La navegación no usa `<ul>/<li>`.** Los enlaces están directamente en el `<nav>`, separados por el carácter `|` incrustado en el HTML. La forma semántica es usar una lista y controlar el separador visual desde CSS:

   ```html
   <nav>
     <ul>
       <li><a href="#">HOME</a></li>
       <li><a href="#">ABOUT US</a></li>
       <li><a href="#">DAILY OFFER</a></li>
       <li><a href="mailto:jlcgmieres@gmail.com">CONTACT US</a></li>
     </ul>
   </nav>
   ```

3. **La imagen está comentada.** El spec requiere una imagen. Puedes mantener el video como bonus y tener la imagen como elemento principal, o usar la imagen como fallback visual. En cualquier caso, el comentado `<!-- <img ...> -->` debería ser un elemento activo.

4. **"Powered by biscuit"** tiene la P en mayúscula y le falta el punto final. El spec especifica: "powered by biscuit." (minúscula, con punto).

### Iteración 4: Párrafos — COMPLETADA (10/10)

- `<p>` ✓
- `<strong>` ✓

### Iteración 5: Cita — PARCIALMENTE COMPLETADA (5/10)

Has usado `<cite>` en lugar de `<blockquote>`. Son elementos distintos:

- `<cite>` → referencia a una fuente, título de una obra, nombre de un autor.
- `<blockquote>` → una cita larga extraída de otra fuente.

La cita "Good code & good coffee, everyday" es el texto de una cita, no el título de una obra. El elemento correcto es `<blockquote>`:

```html
<blockquote>Good code &amp; good coffee, everyday</blockquote>
```

Fíjate también en que el `&` debe estar escapado como `&amp;`.

### Iteración 6: Tabla — PARCIALMENTE COMPLETADA (5/10)

Tienes `<thead>` y `<tbody>`, lo que es un punto positivo. Sin embargo, la estructura de la tabla es incorrecta:

**Problema principal:** has colocado todos los cafés en una sola fila horizontal y todos los tés en otra fila horizontal. La tabla debe tener una columna para cafés y una columna para tés, con cada producto en su propia fila:

```html
<table>
  <caption>
    Menu
  </caption>
  <thead>
    <tr>
      <th>Coffees</th>
      <th>Teas</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Café latte</td>
      <td>Earl Grey</td>
    </tr>
    <tr>
      <td>Americano</td>
      <td>Green Tea</td>
    </tr>
    <tr>
      <td>Macchiato</td>
      <td>Rooibos</td>
    </tr>
    <tr>
      <td>Cappuccino</td>
      <td></td>
    </tr>
  </tbody>
</table>
```

**Otros puntos:**

1. **No hay `<caption>`.** El título de la tabla falta.

2. **El `<th>` de "Lista de tés" está dentro del `<tbody>`.** Los encabezados de sección dentro del cuerpo de una tabla deben gestionarse con `<thead>`, no mezclando `<th>` dentro del `<tbody>`.

3. **El uso de `colspan="4"` resulta de la disposición horizontal.** Al reestructurar a dos columnas, este atributo dejará de ser necesario.

4. **Typo:** "Capuccino" → **Cappuccino**

### Iteración 7: Formulario de Reservas — PARCIALMENTE COMPLETADA (10/15)

**Lo que hiciste bien:**

- `action="#" method="post"` ✓
- `<label for>` en todos los campos ✓
- `<select>` con `value` en las opciones ✓
- `<button type="submit">` ✓
- Placeholder en el input de nombre ✓

**Puntos a corregir:**

1. **El tipo de reserva usa `<select>` en lugar de radio buttons.** El README especifica radio buttons para elegir entre Snack y Breakfast — son dos opciones excluyentes, el caso de uso ideal para radio buttons:

   ```html
   <fieldset>
     <legend>Opciones</legend>
     <input type="radio" id="snack" name="opciones" value="snack" required />
     <label for="snack">Snack</label>
     <input type="radio" id="breakfast" name="opciones" value="breakfast" />
     <label for="breakfast">Breakfast</label>
   </fieldset>
   ```

2. **Faltan atributos `required`** en los campos obligatorios.

### Iteración 8: Pie de página — COMPLETADA (10/10)

- "From the oven with love" ✓
- `mailto:` con email ✓
- Horario con elementos `<time datetime="...">` — es un uso avanzado y correcto ✓
- Opening hours en el footer ✓

El uso de `<time>` con el atributo `datetime` es un detalle muy positivo que va mas allá del ejercicio. Es semántica de nivel profesional.

### Bonus Vídeo — COMPLETADO (5/5 extra)

Video local en `<figure>/<figcaption>` ✓.

### Bonus CSS — COMPLETADO (5/5 extra)

CSS externalizado y aplicado. El badge de validación de W3C en el footer es un toque muy bueno.

## 3. Desglose de Calificación

| Criterio            | Puntuación | Comentario                                                      |
| ------------------- | ---------- | --------------------------------------------------------------- |
| Estructura `<head>` | 10/10      | Completo                                                        |
| Etiquetas `<body>`  | 6/10       | Sin header, nav sin lista, imagen comentada                     |
| Párrafos            | 10/10      | Correcto                                                        |
| Cita                | 5/10       | `<cite>` en lugar de `<blockquote>`, `&` sin escapar            |
| Tabla               | 5/10       | Estructura horizontal incorrecta, sin caption, th en tbody      |
| Formulario          | 10/15      | Select en lugar de radio buttons, sin required                  |
| Pie de página       | 10/10      | Completo, con `<time>`                                          |
| Bonus vídeo         | 5/5        | ✓                                                               |
| Bonus CSS           | 5/5        | ✓                                                               |
| Penalización        | -4         | Imagen comentada, "Powered" con mayúscula, figcaption sin punto |
| **TOTAL**           | **72/100** |                                                                 |

## 4. Revisión de Commits

**Tus commits (propios):**

```
first commit
first commit
```

Dos commits con el mismo mensaje es la principal área de mejora en tu proceso de desarrollo.

**Por qué importa:**

El historial de commits es la documentación del trabajo. "first commit" dos veces no dice absolutamente nada sobre lo que hiciste. Además, si cometiste un error en el primer commit, no tienes forma de volver a un estado intermedio.

**Cómo estructurarlo en la siguiente entrega:**

```
Añadir estructura base del head
Añadir header, nav y main con h1
Añadir imagen con figure y figcaption
Añadir párrafos y cita con blockquote
Añadir tabla del menú
Añadir formulario de reservas
Añadir footer con horario y contacto
Añadir CSS base y fuentes
Añadir video local como bonus
```

Un buen criterio: cuando terminas una iteración del ejercicio y funciona, es un buen momento para commitear.

## 5. Punto Destacable

El uso de `<time datetime="09:00">09:00</time>` en el footer demuestra que investigaste más allá del material del curso. Los elementos de tiempo con `datetime` son importantes para SEO y para herramientas que procesan datos estructurados. Sigue explorando este tipo de etiquetas semánticas avanzadas.

## 6. Próximos Pasos

1. Envolver el `<nav>` en `<header>`
2. Añadir `<ul>/<li>` a la navegación y eliminar los `|` del HTML
3. Descomentar (o añadir) la imagen en `<figure>/<figcaption>`
4. Corregir "Powered by biscuit" → "powered by biscuit."
5. Cambiar `<cite>` por `<blockquote>` y escapar `&` como `&amp;`
6. Reestructurar la tabla: dos columnas verticales con `<caption>`, `<thead>`, `<tbody>` correctos
7. Cambiar el `<select>` de opciones por radio buttons con `<fieldset>/<legend>`
8. Añadir `required` a los campos obligatorios del formulario
9. Validar con: https://validator.w3.org/
