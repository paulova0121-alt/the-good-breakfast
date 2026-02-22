# Evaluación del Ejercicio HTML Breakfast

## Información General

**Alumna:** Paula  
**Ejercicio:** HTML Breakfast - Etiquetas HTML  
**Fecha de evaluación:** 22 de febrero de 2026  
**Calificación final:** 72/100

---

## Análisis por Iteraciones

### Iteración 2: Etiquetas de `<head>` (10/10)

Has completado esta sección correctamente. Observo que:

**Aspectos positivos:**

- El idioma está correctamente establecido con `lang="en"`
- La codificación UTF-8 está presente (`<meta charset="UTF-8">`)
- El título "Urban Toast" aparece correctamente en la pestaña del navegador
- Has incluido el viewport para diseño responsive, lo cual es una buena práctica adicional

**Nota sobre UTF-8:** Las siglas significan "Unicode Transformation Format - 8 bits". Es el estándar que permite mostrar correctamente caracteres de cualquier idioma (tildes, ñ, símbolos especiales, etc.).

---

### Iteración 3: Etiquetas de `<body>` (6/10)

**Lo que has hecho bien:**

- La barra de navegación usa la etiqueta semántica `<nav>` correctamente
- Los enlaces están dentro de `<header>`, que es apropiado
- Has incluido el vídeo (bonus track) en lugar de la imagen estática
- El contenido requerido está presente

**Aspectos a mejorar:**

1. **Error crítico en el título:** Has escrito "breackfast" en lugar de "breakfast". La ortografía es importante, especialmente en títulos principales.

2. **Uso incorrecto de etiquetas de encabezado:** Observa tu código:

   ```html
   <h1>the good breackfast</h1>
   <h4>Here you will find all sorts of delicious treats</h4>
   <h5>powered by biscuit.</h5>
   <h6>From the oven with love</h6>
   ```

   Estás usando h1, h4, h5, h6... pero te saltas h2 y h3. Los encabezados deben seguir una jerarquía lógica, como los capítulos de un libro:
   - `<h1>` es el título principal (solo debe haber uno por página)
   - `<h2>` son las secciones principales
   - `<h3>` son subsecciones de h2
   - Y así sucesivamente...

   **Mejor opción:**
   - "The good breakfast" → `<h1>` (correcto)
   - "Here you will find..." → `<p>` (es un párrafo, no un encabezado)
   - "powered by biscuit" → `<figcaption>` (es un pie de foto/vídeo)
   - "From the oven with love" → `<p>` dentro del `<footer>` (es texto de pie de página)

3. **Falta semántica para el contenido multimedia:** El vídeo debería estar dentro de una etiqueta `<figure>` y el texto "powered by biscuit" dentro de `<figcaption>`:

   ```html
   <figure>
     <iframe ...></iframe>
     <figcaption>powered by biscuit.</figcaption>
   </figure>
   ```

4. **Barra de navegación:** Los enlaces dicen "MENU" pero en las instrucciones dice "DAILY OFFER". Verifica que coincidan con lo solicitado.

---

### Iteración 4: Párrafos (8/10)

**Aspectos positivos:**

- El párrafo con el texto sobre el restaurante está incluido
- Has usado `<b>` para resaltar "quality ingredients"

**Mejora recomendada:**

- En lugar de `<b>` (que solo hace el texto visualmente en negrita), usa `<strong>`. La diferencia es importante:
  - `<b>` = Bold (solo visual, sin significado)
  - `<strong>` = Importante (tiene significado semántico, útil para lectores de pantalla)

  La instrucción dice "texto importante", por lo que `<strong>` es más apropiado.

**Error menor:** Hay un espacio faltante después del punto: "code.An" debería ser "code. An".

---

### Iteración 5: Citas (4/10)

Has usado la etiqueta `<q>`:

```html
<q> Good code & good coffee, everyday </q>
```

**Problema:** La etiqueta `<q>` es para citas cortas en línea (añade comillas automáticamente). La instrucción pide usar "la etiqueta de cita en bloque" para destacar la frase, lo que indica que necesitas `<blockquote>`:

```html
<blockquote>Good code & good coffee, everyday</blockquote>
```

La diferencia:

- `<q>` = cita corta dentro de un párrafo ("como esto")
- `<blockquote>` = cita destacada en un bloque separado, con indentación visual

---

### Iteración 6: Listas y Bonus Tabla (9/10)

**Excelente trabajo aquí.** Has ido directamente al bonus y creado una tabla en lugar de listas simples. La tabla está bien estructurada con:

- `<table>` correctamente usado
- `<tr>` para filas
- `<th>` para encabezados ("Coffee" y "Tea")
- `<td>` para celdas de datos
- Imágenes con atributos `alt`

**Aspectos positivos adicionales:**

- Has incluido más variedad de la solicitada (4 tipos de café y 4 de té en lugar de 4 y 3)
- Las imágenes hacen la tabla más visual y atractiva

**Pequeña mejora:**

- El atributo `border="1"` está obsoleto (deprecated). En HTML5 moderno, los estilos visuales como bordes se controlan con CSS. Has compensado esto con tu hoja de estilos, lo cual está bien, pero puedes eliminar `border="1"` del HTML.

**Nota sobre el encabezado del menú:** La instrucción pedía "una cabecera que indique el menú". Podrías haber añadido un `<h2>Menú</h2>` o similar antes de la tabla, aunque el contenido visual es claro.

---

### Iteración 7: Formulario de Reservas (5/15)

Esta sección necesita bastante trabajo. Has incluido los elementos básicos, pero hay varios errores estructurales importantes:

**Problemas identificados:**

1. **Formulario duplicado:** Tienes dos etiquetas `<form>`:

   ```html
   <form action="1">
     <h2>Reservas aqui</h2>
     <form></form>
   </form>
   ```

   Solo debe haber una etiqueta de apertura `<form>` y una de cierre `</form>`.

2. **Label mal posicionado:** El `<label>` para "Nombre" está DESPUÉS del `<input>`, cuando debería estar ANTES o usar el atributo `for`:

   **Opción 1 - Label antes:**

   ```html
   <label>Nombre</label> <input type="text" />
   ```

   **Opción 2 - Label con for (mejor):**

   ```html
   <label for="nombre">Nombre</label>
   <input type="text" id="nombre" name="nombre" />
   ```

   La opción 2 es mejor porque el atributo `for` conecta la etiqueta con el campo, mejorando la accesibilidad.

3. **Falta el atributo `name` en el input del nombre:** Cada input de formulario necesita un `name` para que el servidor pueda identificar los datos enviados.

4. **Ortografía:**
   - "breackfast" → "breakfast"
   - "Reservas aqui" → "Reservas Aquí" (con tilde)

5. **Textos como párrafos:** "Tipo de pedido" y "Asistentes" están en etiquetas `<p>`, pero sería más semántico y accesible usar `<label>`:

   ```html
   <label for="tipo-pedido">Tipo de pedido</label>
   <select name="tipo-pedido" id="tipo-pedido">
     ...
   </select>
   ```

6. **Los `<select>` sin etiquetas asociadas:** Ambos selectores necesitan estar vinculados con sus labels mediante los atributos `for` e `id`.

**Aspectos positivos:**

- Has incluido todos los elementos solicitados (nombre, selección de comida, cantidad de personas, botón)
- El selector de personas tiene las 4 opciones requeridas (1-4)
- El botón de envío está presente

---

### Iteración 8: Elementos del pie de página (6/10)

**Lo que has hecho:**

- Has incluido un enlace "Contact" en el footer
- Has añadido el horario de apertura

**Problemas y mejoras:**

1. **Error en el email:** El `href` tiene un error:

   ```html
   <a href="mailto@coffe.es:">Contact</a>
   ```

   Debería ser:

   ```html
   <a href="mailto:coffee@urbantoast.com">Contact Us</a>
   ```

   Nota la diferencia:
   - `mailto:` (con dos puntos después)
   - Una dirección de email real
   - "coffee" se escribe con doble 'e', no "coffe"

2. **El horario podría estructurarse mejor:** Has usado párrafos separados, lo cual funciona, pero considera usar una lista de definiciones `<dl>` que es más semántica:

   ```html
   <dl>
     <dt>Lunes a Viernes:</dt>
     <dd>08:30 a 14:00 - 16:30 a 19:30</dd>

     <dt>Sábados:</dt>
     <dd>10:00 a 13:30</dd>

     <dt>Domingos:</dt>
     <dd>Cerrado</dd>
   </dl>
   ```

3. **Ortografía:** "Sabados" necesita tilde → "Sábados"

---

### Bonus Track: Vídeo (5/5 puntos extra)

Muy bien. Has sustituido la imagen por un vídeo de YouTube usando `<iframe>`. El iframe está correctamente configurado con los atributos necesarios para la funcionalidad de YouTube.

**Nota sobre `frameborder`:** Este atributo está obsoleto en HTML5. En lugar de `frameborder="0"`, usa CSS:

```css
iframe {
  border: none;
}
```

---

### Bonus Bonus: CSS (5/5 puntos extra)

Has añadido estilos CSS, lo cual es estupendo y muestra tu interés por hacer la página más visual. Valoro esto como un plus y no voy a entrar a corregir el CSS en detalle (como acordamos), pero te felicito por el esfuerzo.

**Observaciones positivas:**

- Colores coordinados que dan personalidad a la página
- Estilos para la tabla que mejoran su legibilidad
- Uso de selectores para diferentes elementos

---

## Estructura General y Semántica HTML

### Aspectos Positivos:

1. Has usado etiquetas semánticas: `<header>`, `<nav>`, `<main>`, `<footer>`
2. La estructura general del documento es correcta
3. Demuestras comprensión de la organización por secciones

### Áreas de Mejora:

1. **El `<footer>` está dentro de `<main>`:**

   El pie de página debería estar al mismo nivel que `<main>`, no dentro de él:

   ```html
   <body>
     <header>...</header>
     <main>...</main>
     <footer>...</footer>
   </body>
   ```

   Piensa en `<main>` como el contenido principal único de la página, mientras que `<footer>` es información complementaria que está fuera de ese contenido principal.

2. **Jerarquía de encabezados inconsistente:** Como mencioné antes, estás usando h1, h4, h5, h6 sin seguir el orden lógico. Esto dificulta la navegación para personas que usan lectores de pantalla.

3. **Elementos de bloque vs. línea:** Has usado correctamente la mayoría, pero recuerda:
   - Elementos de bloque: `<div>`, `<p>`, `<h1>`-`<h6>`, `<section>`, `<article>` (ocupan todo el ancho disponible)
   - Elementos de línea: `<span>`, `<a>`, `<strong>`, `<em>` (ocupan solo el espacio de su contenido)

---

## Archivo contactUs.html

Has creado un archivo adicional `contactUs.html` que no estaba en las instrucciones, lo cual muestra iniciativa. Sin embargo, tiene algunos problemas:

**Problemas:**

1. **Falta `<!DOCTYPE html>`:** Siempre debe ser la primera línea de cualquier documento HTML
2. **Falta el `<head>` completo:** No tiene la estructura mínima
3. **Labels mal posicionados:** Están después de los inputs
4. **Falta el atributo `for` en los labels**
5. **Los inputs no tienen `name` ni `id`**
6. **El segundo input debería ser `<textarea>`** para mensajes largos, no `<input type="text">`

**Consejo:** Este archivo no era necesario para completar el ejercicio. Es mejor concentrarse primero en hacer bien lo que se pide antes de añadir extras. Sin embargo, la iniciativa es positiva.

---

## Análisis de Commits y Buenas Prácticas Git

Has hecho solo un commit para tu trabajo:

```
085f799 - desyuno con html
```

### Problemas con este commit:

1. **Error ortográfico:** "desyuno" → "desayuno"
2. **Mensaje poco descriptivo:** No explica qué cambios específicos incluye
3. **Todo en un único commit:** Para un ejercicio con 8 iteraciones, lo ideal habría sido hacer commits incrementales

### Qué son los buenos mensajes de commit:

Un buen mensaje de commit debe:

- Estar en **imperativo**: "Add", "Fix", "Update", "Remove" (como si dieras una orden)
- Ser **específico**: Describir qué cambia exactamente
- Ser **conciso**: La primera línea debe ser corta (50 caracteres aproximadamente)
- Opcionalmente incluir **contexto** en líneas adicionales

### Comparación de tus commits con los del repositorio original:

**Commits del formador (Buenos ejemplos):**

```
f2acd21 - Expand README with current HTML5 tags list
20496c7 - Revise Iteration 5 and update formatting details
d91ce47 - Add guidelines for HTML development mentoring
e7d492e - Add delivery section to README
```

Observa que:

- Usan verbos en imperativo (Expand, Revise, Add)
- Son específicos sobre qué se cambió
- Son fáciles de entender sin ver el código

**Tu commit:**

```
085f799 - desyuno con html
```

### Sugerencias para futuros proyectos:

Para un ejercicio como este, los commits ideales habrían sido:

```
Add basic HTML structure with head and body
Add navigation bar and main heading
Add restaurant description paragraph with emphasis
Add blockquote for coffee shop motto
Add menu table with coffee and tea options
Add reservation form with inputs and selects
Add footer with contact link and opening hours
Replace image with YouTube video
Add CSS styles for colors and table layout
```

### Estrategia de commits recomendada:

1. **Commit frecuente:** Cada vez que completes una iteración o una funcionalidad
2. **Un cambio lógico por commit:** No mezcles cosas no relacionadas
3. **Mensajes claros:** Cualquiera que lea el historial debe entender qué hiciste sin ver el código
4. **Usar el imperativo:** "Add navbar" no "Added navbar" o "Adding navbar"
5. **Primera letra en mayúscula:** Es una convención ampliamente adoptada

### Ejemplo de flujo de trabajo:

```bash
# Completas la iteración 2
git add index.html
git commit -m "Add HTML head section with metadata and title"

# Completas la iteración 3
git add index.html
git commit -m "Add navigation bar and main content structure"

# Y así sucesivamente...
```

---

## Validación W3C

Las instrucciones pedían validar tu HTML con el validador del W3C (https://validator.w3.org/). Es importante que lo hagas porque:

1. **Detecta errores** que pueden no ser visibles en el navegador
2. **Mejora la compatibilidad** entre diferentes navegadores
3. **Enseña buenas prácticas** de HTML estándar
4. **Garantiza accesibilidad** básica

Si validas tu `index.html` actual, encontrarás varios errores que hemos discutido:

- Formulario duplicado
- Estructura incorrecta del `<footer>` dentro de `<main>` (esto en realidad es válido, pero no semánticamente ideal)
- Atributos obsoletos como `frameborder`

**Recomendación:** Después de corregir los errores que hemos comentado, valida tu HTML y corrige cualquier error adicional que encuentres.

---

## Puntos Fuertes de tu Trabajo

Quiero resaltar lo que has hecho bien porque hay varios aspectos positivos:

1. **Estructura semántica:** Has usado las etiquetas semánticas modernas (`<header>`, `<nav>`, `<main>`, `<footer>`) en lugar de solo `<div>`
2. **Iniciativa:** Has ido más allá añadiendo CSS y un archivo adicional
3. **Bonus completados:** Has incluido el vídeo y estilos CSS
4. **Tabla avanzada:** En lugar de listas simples, decidiste hacer una tabla con imágenes, lo cual es más complejo
5. **Contenido completo:** Casi todos los elementos requeridos están presentes

---

## Recomendaciones de Estudio

Para mejorar en las áreas donde has tenido dificultades, te recomiendo:

### 1. Jerarquía de Encabezados (h1-h6)

- **Recurso:** MDN Web Docs - Headings
- **Concepto clave:** Los encabezados son como el índice de un libro; deben seguir un orden lógico

### 2. Formularios HTML

- **Recurso:** MDN Web Docs - HTML Forms
- **Práctica:** Crear varios formularios simples con diferentes tipos de inputs
- **Concepto clave:** La asociación entre `<label>` e `<input>` mediante `for` e `id`

### 3. Etiquetas semánticas

- **Recurso:** HTML5 Doctor - Element Index
- **Concepto clave:** Entender CUÁNDO usar `<strong>` vs `<b>`, `<blockquote>` vs `<q>`, `<figure>` vs `<div>`

### 4. Buenas prácticas Git

- **Recurso:** "Conventional Commits" (convencionalcommits.org)
- **Práctica:** En tu próximo proyecto, haz un commit cada vez que completes una pequeña tarea
- **Concepto clave:** Los commits cuentan la historia de tu proyecto

---

## Plan de Acción para Corregir

Si quieres mejorar tu calificación, te sugiero corregir estos puntos en orden de prioridad:

### Prioritario (impacto alto):

1. Corregir la jerarquía de encabezados (h1, h2, h3...)
2. Arreglar el formulario de reservas (estructura, labels, atributos)
3. Cambiar `<q>` por `<blockquote>` en la cita
4. Mover el `<footer>` fuera de `<main>`
5. Corregir el enlace de email (`mailto:`)

### Importante (impacto medio):

6. Añadir `<figure>` y `<figcaption>` para el vídeo
7. Cambiar `<b>` por `<strong>`
8. Corregir todos los errores ortográficos
9. Arreglar labels del formulario con `for` e `id`

### Recomendado (mejoras):

10. Validar con W3C y corregir errores
11. Eliminar atributos obsoletos (`frameborder`, `border`)
12. Mejorar la estructura de `contactUs.html` o eliminarlo

---

## Calificación Detallada

| Sección                    | Puntos Obtenidos | Puntos Máximos | Observaciones                           |
| -------------------------- | ---------------- | -------------- | --------------------------------------- |
| Iteración 2 (head)         | 10               | 10             | Completo y correcto                     |
| Iteración 3 (body básico)  | 6                | 10             | Jerarquía de encabezados incorrecta     |
| Iteración 4 (párrafos)     | 8                | 10             | Usar strong en lugar de b               |
| Iteración 5 (citas)        | 4                | 10             | Usar blockquote en lugar de q           |
| Iteración 6 (listas/tabla) | 9                | 10             | Excelente tabla, falta encabezado       |
| Iteración 7 (formulario)   | 5                | 15             | Múltiples errores estructurales         |
| Iteración 8 (footer)       | 6                | 10             | Error en mailto, mejorable              |
| Estructura general         | 9                | 15             | Footer mal ubicado, semántica mejorable |
| **BONUS: Vídeo**           | **+5**           | -              | Completado correctamente                |
| **BONUS: CSS**             | **+5**           | -              | Añadido con buena intención             |
| Commits y Git              | 5                | 10             | Un solo commit poco descriptivo         |
| **TOTAL**                  | **72**           | **100**        |                                         |

---

## Mensaje Final

Paula, has hecho un trabajo que demuestra esfuerzo e interés por aprender. Tu página tiene contenido, estructura y hasta estilos CSS adicionales. Esto es positivo.

Sin embargo, hay conceptos fundamentales de HTML que necesitas reforzar:

- La jerarquía correcta de encabezados
- La estructura semántica de formularios
- La diferencia entre etiquetas similares (q vs blockquote, b vs strong)
- Las buenas prácticas de Git

No te desanimes por la calificación. Los errores son parte natural del aprendizaje, y cada uno de los que has cometido te está enseñando algo importante. Lo crucial es que entiendas el "por qué" detrás de cada corrección.

**Próximos pasos:**

1. Lee esta evaluación con calma
2. Investiga los conceptos que no te queden claros
3. Corrige los errores prioritarios
4. Valida tu HTML en el W3C
5. En tu próximo proyecto, practica hacer commits frecuentes y descriptivos

Recuerda: El desarrollo web es un camino de aprendizaje continuo. Cada proyecto te hace mejor que el anterior. Sigue practicando y no tengas miedo de experimentar.

Si tienes dudas sobre alguna de las correcciones o necesitas que te explique algún concepto con más ejemplos, no dudes en preguntar.

Adelante con tu próximo desafío.
