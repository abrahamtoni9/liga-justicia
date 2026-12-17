# Guía completa de Markdown para GitHub

Cada tema muestra el **código** que se escribe y el **resultado** que se obtiene.

- **Parte 1:** todo lo que trae el PDF *Markdown Syntax*.
- **Parte 2:** funciones que el PDF no incluye.

Los resultados se ven completos en GitHub. Otros visores pueden no mostrar algunas funciones, como alertas, emojis por código, Mermaid o fórmulas.

## Índice

**Parte 1: contenido del PDF**

1. [Encabezados](#1-encabezados)
2. [Énfasis](#2-énfasis)
3. [Listas](#3-listas)
4. [Imágenes](#4-imágenes)
5. [Enlaces](#5-enlaces)
6. [Citas](#6-citas)
7. [Escapar caracteres](#7-escapar-caracteres)
8. [Menciones](#8-menciones)
9. [Referencias a issues y pull requests](#9-referencias-a-issues-y-pull-requests)
10. [Emojis](#10-emojis)
11. [Bloques de código](#11-bloques-de-código)
12. [Listas de tareas](#12-listas-de-tareas)
13. [Tablas](#13-tablas)

**Parte 2: funciones agregadas**

14. [Párrafos y saltos de línea](#14-párrafos-y-saltos-de-línea)
15. [Línea horizontal](#15-línea-horizontal)
16. [Tachado y énfasis combinado](#16-tachado-y-énfasis-combinado)
17. [Código en línea](#17-código-en-línea)
18. [Encabezados alternativos](#18-encabezados-alternativos)
19. [Más tipos de enlaces](#19-más-tipos-de-enlaces)
20. [Más opciones de imágenes](#20-más-opciones-de-imágenes)
21. [Más sobre listas](#21-más-sobre-listas)
22. [Citas anidadas](#22-citas-anidadas)
23. [Tablas avanzadas](#23-tablas-avanzadas)
24. [Código avanzado](#24-código-avanzado)
25. [Alertas](#25-alertas)
26. [Notas al pie](#26-notas-al-pie)
27. [Secciones desplegables](#27-secciones-desplegables)
28. [Etiquetas HTML útiles](#28-etiquetas-html-útiles)
29. [Comentarios ocultos](#29-comentarios-ocultos)
30. [Fórmulas matemáticas](#30-fórmulas-matemáticas)
31. [Diagramas Mermaid](#31-diagramas-mermaid)
32. [Mapas y modelos 3D](#32-mapas-y-modelos-3d)
33. [Insignias](#33-insignias)
34. [Funciones de issues y pull requests](#34-funciones-de-issues-y-pull-requests)
35. [Lo que GitHub no soporta](#35-lo-que-github-no-soporta)
36. [Resumen rápido](#36-resumen-rápido)

---

# Parte 1: contenido del PDF

## 1. Encabezados

De uno a seis `#`, seguidos de un espacio. El PDF muestra los niveles 1, 2 y 6.

**Código:**

```markdown
# Esto es un h1
## Esto es un h2
### Esto es un h3
#### Esto es un h4
##### Esto es un h5
###### Esto es un h6
```

**Resultado:**

> # Esto es un h1
> ## Esto es un h2
> ### Esto es un h3
> #### Esto es un h4
> ##### Esto es un h5
> ###### Esto es un h6

## 2. Énfasis

**Código:**

```markdown
*Este texto va en cursiva*

_Este también va en cursiva_

**Este texto va en negrita**

__Este también va en negrita__

*Se **pueden** combinar*
```

**Resultado:**

*Este texto va en cursiva*

_Este también va en cursiva_

**Este texto va en negrita**

__Este también va en negrita__

*Se **pueden** combinar*

## 3. Listas

### Sin orden

**Código:**

```markdown
* Item 1
* Item 2
  * Item 2a
  * Item 2b
```

**Resultado:**

* Item 1
* Item 2
  * Item 2a
  * Item 2b

### Con orden

**Código:**

```markdown
1. Item 1
2. Item 2
3. Item 3
   * Item 3a
   * Item 3b
```

**Resultado:**

1. Item 1
2. Item 2
3. Item 3
   * Item 3a
   * Item 3b

Para anidar, alineá el subítem con el texto del ítem padre: 2 espacios bajo `*` y 3 espacios bajo `1.`.

## 4. Imágenes

Formato: `![Texto alternativo](url)`

**Código:**

```markdown
![Logo de GitHub](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
```

**Resultado:**

![Logo de GitHub](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

El PDF usa una ruta del propio repositorio: `![GitHub Logo](/images/logo.png)`. Esa forma solo funciona si el archivo existe en el repositorio.

## 5. Enlaces

**Código:**

```markdown
http://github.com - ¡automático!

[GitHub](http://github.com)
```

**Resultado:**

http://github.com - ¡automático!

[GitHub](http://github.com)

## 6. Citas

**Código:**

```markdown
Como dijo Grace Hopper:

> Siempre me interesó más
> el futuro que el pasado.
```

**Resultado:**

Como dijo Grace Hopper:

> Siempre me interesó más
> el futuro que el pasado.

## 7. Escapar caracteres

La barra invertida `\` muestra un carácter especial tal cual.

**Código:**

```markdown
*sin escapar*

\*asteriscos literales\*
```

**Resultado:**

*sin escapar*

\*asteriscos literales\*

Caracteres que lista el PDF:

| Carácter | Nombre | Se escribe |
| :---: | --- | --- |
| \\ | barra invertida | `\\` |
| \` | acento grave | `` \` `` |
| \* | asterisco | `\*` |
| \_ | guion bajo | `\_` |
| \{ \} | llaves | `\{ \}` |
| \[ \] | corchetes | `\[ \]` |
| \( \) | paréntesis | `\( \)` |
| \# | numeral | `\#` |
| \+ | signo más | `\+` |
| \- | signo menos o guion | `\-` |
| \. | punto | `\.` |
| \! | signo de exclamación | `\!` |

También se pueden escapar otros signos, como `\<`, `\>`, `\|` y `\~`.

## 8. Menciones

`@` seguido del usuario le envía una notificación. También sirve para equipos de una organización.

**Código:**

```markdown
@octocat ¿podés revisar esto?

@mi-organizacion/mi-equipo ¿pueden opinar?
```

**Resultado** (en un issue, pull request o comentario):

[@octocat](https://github.com/octocat) ¿podés revisar esto?

La mención al equipo se convierte en enlace solo si el equipo existe y tenés acceso.

## 9. Referencias a issues y pull requests

El número de un issue o pull request se convierte en enlace.

**Código:**

```markdown
#1
github-flavored-markdown#1
defunkt/github-flavored-markdown#1
```

**Resultado:**

| Se escribe | Enlaza a |
| --- | --- |
| `#1` | issue o PR 1 del mismo repositorio |
| `usuario#1` | issue o PR 1 del fork de ese usuario |
| `usuario/repositorio#1` | issue o PR 1 de otro repositorio |

Funciona en issues, pull requests y comentarios. **No** funciona en archivos del repositorio, como `README.md`: ahí usá un enlace normal.

## 10. Emojis

**Código:**

```markdown
¡GitHub soporta emojis!
:+1: :sparkles: :camel: :tada:
:rocket: :metal: :octocat:
```

**Resultado:**

¡GitHub soporta emojis!
:+1: :sparkles: :camel: :tada:
:rocket: :metal: :octocat:

Otros códigos frecuentes:

| Código | Resultado | Código | Resultado |
| --- | :---: | --- | :---: |
| `:white_check_mark:` | :white_check_mark: | `:x:` | :x: |
| `:warning:` | :warning: | `:bug:` | :bug: |
| `:fire:` | :fire: | `:bulb:` | :bulb: |
| `:memo:` | :memo: | `:lock:` | :lock: |
| `:heart:` | :heart: | `:eyes:` | :eyes: |

También podés pegar el emoji directamente: 🚀. Lista completa: [emoji-cheat-sheet](https://github.com/ikatyang/emoji-cheat-sheet).

## 11. Bloques de código

### Con cuatro espacios

**Código:**

```markdown
    function test() {
      console.log("con cuatro espacios");
    }
```

**Resultado:**

    function test() {
      console.log("con cuatro espacios");
    }

### Con tres acentos graves y lenguaje

El nombre del lenguaje activa los colores.

**Código:**

````markdown
```javascript
function test() {
  console.log("mirá, sin espacios");
}
```
````

**Resultado:**

```javascript
function test() {
  console.log("mirá, sin espacios");
}
```

## 12. Listas de tareas

**Código:**

```markdown
- [x] esta tarea está completa
- [ ] esta tarea está incompleta
- [x] admite menciones, referencias, [enlaces](https://github.com), **formato** y <del>etiquetas</del>
- [x] requiere sintaxis de lista (ordenada o sin orden)
```

**Resultado:**

- [x] esta tarea está completa
- [ ] esta tarea está incompleta
- [x] admite menciones, referencias, [enlaces](https://github.com), **formato** y <del>etiquetas</del>
- [x] requiere sintaxis de lista (ordenada o sin orden)

## 13. Tablas

Guiones `-` debajo de la primera fila y barras `|` entre columnas.

**Código:**

```markdown
Primer encabezado | Segundo encabezado
------------ | -------------
Celda 1 | Celda 2
Columna 1 | Columna 2
```

**Resultado:**

Primer encabezado | Segundo encabezado
------------ | -------------
Celda 1 | Celda 2
Columna 1 | Columna 2

---

# Parte 2: funciones agregadas

## 14. Párrafos y saltos de línea

Una línea vacía separa párrafos. Para un salto dentro del mismo párrafo, usá `\` al final, dos espacios al final o `<br>`.

**Código:**

```markdown
Primer párrafo.

Segundo párrafo.

Línea uno\
Línea dos con barra invertida

Línea uno<br>Línea dos con br
```

**Resultado:**

Primer párrafo.

Segundo párrafo.

Línea uno\
Línea dos con barra invertida

Línea uno<br>Línea dos con br

En comentarios de issues y pull requests, un Enter simple ya crea el salto. En archivos `.md`, no.

## 15. Línea horizontal

**Código:**

```markdown
Arriba

---

Abajo
```

**Resultado:**

Arriba

---

Abajo

También valen `***` y `___`. Dejá una línea vacía antes de `---`; si no, el texto de arriba se vuelve encabezado.

## 16. Tachado y énfasis combinado

**Código:**

```markdown
~~Texto tachado~~

***Negrita y cursiva***

**Negrita con _cursiva_ adentro**

~~**Negrita tachada**~~
```

**Resultado:**

~~Texto tachado~~

***Negrita y cursiva***

**Negrita con _cursiva_ adentro**

~~**Negrita tachada**~~

## 17. Código en línea

**Código:**

```markdown
Usá `git status` para ver los cambios.

Para mostrar un acento grave: `` `codigo` ``
```

**Resultado:**

Usá `git status` para ver los cambios.

Para mostrar un acento grave: `` `codigo` ``

## 18. Encabezados alternativos

Solo existen para los niveles 1 y 2.

**Código:**

```markdown
Título nivel 1
==============

Título nivel 2
--------------
```

**Resultado:**

> Título nivel 1
> ==============
>
> Título nivel 2
> --------------

## 19. Más tipos de enlaces

### Con título al pasar el mouse

**Código:**

```markdown
[GitHub](https://github.com "Ir a GitHub")
```

**Resultado:**

[GitHub](https://github.com "Ir a GitHub")

### Por referencia

**Código:**

```markdown
Leé la [documentación][docs] o visitá [GitHub].

[docs]: https://docs.github.com
[GitHub]: https://github.com
```

**Resultado:**

Leé la [documentación][docs] o visitá [GitHub].

[docs]: https://docs.github.com
[GitHub]: https://github.com

### A una sección del mismo documento

El ancla es el título en minúsculas, sin puntuación y con guiones en lugar de espacios. Los acentos se conservan.

**Código:**

```markdown
[Ir a Tablas](#13-tablas)
```

**Resultado:**

[Ir a Tablas](#13-tablas)

### Ancla propia

**Código:**

```markdown
<a name="mi-ancla"></a>
Este es el destino.

[Ir al destino](#mi-ancla)
```

**Resultado:**

<a name="mi-ancla"></a>
Este es el destino.

[Ir al destino](#mi-ancla)

### A archivos del repositorio

**Código:**

```markdown
[Guía de contribución](docs/CONTRIBUTING.md)
[Archivo en la carpeta superior](../README.md)
```

**Resultado:** un enlace al archivo en la rama que estás viendo. Requiere que el archivo exista.

### Automáticos y correo

**Código:**

```markdown
<https://github.com>

<persona@example.com>
```

**Resultado:**

<https://github.com>

<persona@example.com>

## 20. Más opciones de imágenes

### Con tamaño

Markdown no permite definir el tamaño. Usá HTML.

**Código:**

```html
<img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" alt="Logo" width="60">
```

**Resultado:**

<img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" alt="Logo" width="60">

### Centrada

**Código:**

```html
<p align="center">
  <img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" alt="Logo" width="60">
</p>
```

**Resultado:**

<p align="center">
  <img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" alt="Logo" width="60">
</p>

### Con enlace

**Código:**

```markdown
[![Logo de GitHub](https://github.githubassets.com/favicons/favicon.png)](https://github.com)
```

**Resultado:**

[![Logo de GitHub](https://github.githubassets.com/favicons/favicon.png)](https://github.com)

### Según tema claro u oscuro

**Código:**

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo-claro.png">
  <source media="(prefers-color-scheme: light)" srcset="logo-oscuro.png">
  <img alt="Logo del proyecto" src="logo-oscuro.png">
</picture>
```

**Resultado:** `logo-claro.png` en tema oscuro y `logo-oscuro.png` en tema claro. Reemplazá los nombres por imágenes tuyas.

### Videos y archivos

Arrastrá el archivo al editor de GitHub. GitHub lo sube y escribe el enlace por vos.

## 21. Más sobre listas

### Otros símbolos y número inicial

**Código:**

```markdown
- Con guion

+ Con signo más

5. Empieza en cinco
6. Sigue en seis
```

**Resultado:**

- Con guion

+ Con signo más

5. Empieza en cinco
6. Sigue en seis

### Numeración automática

Solo cuenta el primer número.

**Código:**

```markdown
1. Primero
1. Segundo
1. Tercero
```

**Resultado:**

1. Primero
1. Segundo
1. Tercero

### Con párrafos y código adentro

**Código:**

````markdown
1. Cloná el repositorio:

   ```bash
   git clone https://github.com/octocat/Hello-World.git
   ```

2. Entrá a la carpeta.

   Este párrafo pertenece al punto 2.
````

**Resultado:**

1. Cloná el repositorio:

   ```bash
   git clone https://github.com/octocat/Hello-World.git
   ```

2. Entrá a la carpeta.

   Este párrafo pertenece al punto 2.

### Tareas anidadas

**Código:**

```markdown
- [ ] Publicar versión
  - [x] Escribir pruebas
  - [ ] Crear etiqueta
```

**Resultado:**

- [ ] Publicar versión
  - [x] Escribir pruebas
  - [ ] Crear etiqueta

## 22. Citas anidadas

**Código:**

```markdown
> Cita principal
>
> > Respuesta dentro de la cita
>
> - También admite listas
> - Y **formato**
```

**Resultado:**

> Cita principal
>
> > Respuesta dentro de la cita
>
> - También admite listas
> - Y **formato**

## 23. Tablas avanzadas

### Alineación

`:---` alinea a la izquierda, `:---:` al centro y `---:` a la derecha.

**Código:**

```markdown
| Izquierda | Centro | Derecha |
| :--- | :---: | ---: |
| Pan | 2 | 100 |
| Leche | 10 | 2500 |
```

**Resultado:**

| Izquierda | Centro | Derecha |
| :--- | :---: | ---: |
| Pan | 2 | 100 |
| Leche | 10 | 2500 |

### Formato, saltos y barra literal

**Código:**

```markdown
| Función | Ejemplo |
| --- | --- |
| Formato | **negrita**, `codigo`, [enlace](https://github.com) |
| Salto de línea | uno<br>dos |
| Barra literal | a \| b |
```

**Resultado:**

| Función | Ejemplo |
| --- | --- |
| Formato | **negrita**, `codigo`, [enlace](https://github.com) |
| Salto de línea | uno<br>dos |
| Barra literal | a \| b |

### Celdas combinadas

Requieren HTML.

**Código:**

```html
<table>
  <tr><th colspan="2">Encabezado combinado</th></tr>
  <tr><td>A</td><td>B</td></tr>
</table>
```

**Resultado:**

<table>
  <tr><th colspan="2">Encabezado combinado</th></tr>
  <tr><td>A</td><td>B</td></tr>
</table>

## 24. Código avanzado

### Diferencias

**Código:**

````markdown
```diff
- línea eliminada
+ línea agregada
  línea sin cambios
```
````

**Resultado:**

```diff
- línea eliminada
+ línea agregada
  línea sin cambios
```

### Otros lenguajes

Identificadores comunes: `bash`, `powershell`, `python`, `java`, `php`, `sql`, `html`, `css`, `json`, `yaml`, `typescript`, `text`.

**Código:**

````markdown
```sql
SELECT nombre FROM clientes WHERE activo = 1;
```
````

**Resultado:**

```sql
SELECT nombre FROM clientes WHERE activo = 1;
```

### Mostrar acentos graves dentro de un bloque

Rodeá el bloque con cuatro acentos graves.

**Código:**

`````markdown
````markdown
```bash
git status
```
````
`````

**Resultado:**

````markdown
```bash
git status
```
````

## 25. Alertas

**Código:**

```markdown
> [!NOTE]
> Información útil.

> [!TIP]
> Un consejo.

> [!IMPORTANT]
> Información clave.

> [!WARNING]
> Requiere atención inmediata.

> [!CAUTION]
> Acción con riesgo o consecuencias negativas.
```

**Resultado:**

> [!NOTE]
> Información útil.

> [!TIP]
> Un consejo.

> [!IMPORTANT]
> Información clave.

> [!WARNING]
> Requiere atención inmediata.

> [!CAUTION]
> Acción con riesgo o consecuencias negativas.

No se pueden poner dentro de otros elementos, como listas o desplegables.

## 26. Notas al pie

**Código:**

```markdown
Markdown apareció en 2004[^1] y GitHub usa su propia variante[^gfm].

[^1]: Lo creó John Gruber.
[^gfm]: Se llama GitHub Flavored Markdown.
```

**Resultado:**

Markdown apareció en 2004[^1] y GitHub usa su propia variante[^gfm].

[^1]: Lo creó John Gruber.
[^gfm]: Se llama GitHub Flavored Markdown.

Las notas aparecen siempre al final del documento. No funcionan en wikis.

## 27. Secciones desplegables

Dejá una línea vacía después de `</summary>` para que el Markdown interno funcione. `<details open>` la muestra abierta.

**Código:**

```markdown
<details>
<summary>Hacé clic para ver más</summary>

Contenido **oculto** con una lista:

- Uno
- Dos

</details>
```

**Resultado:**

<details>
<summary>Hacé clic para ver más</summary>

Contenido **oculto** con una lista:

- Uno
- Dos

</details>

## 28. Etiquetas HTML útiles

| Función | Código | Resultado |
| --- | --- | --- |
| Subíndice | `H<sub>2</sub>O` | H<sub>2</sub>O |
| Superíndice | `x<sup>2</sup>` | x<sup>2</sup> |
| Subrayado | `<ins>texto</ins>` | <ins>texto</ins> |
| Tachado | `<del>texto</del>` | <del>texto</del> |
| Teclas | `<kbd>Ctrl</kbd> + <kbd>C</kbd>` | <kbd>Ctrl</kbd> + <kbd>C</kbd> |
| Entidad | `&copy; &rarr; &hearts;` | &copy; &rarr; &hearts; |

### Texto centrado

**Código:**

```html
<div align="center">

**Texto centrado**

</div>
```

**Resultado:**

<div align="center">

**Texto centrado**

</div>

## 29. Comentarios ocultos

**Código:**

```markdown
Texto visible.

<!-- Este comentario no se ve en la página -->
```

**Resultado:**

Texto visible.

<!-- Este comentario no se ve en la página -->

El comentario sigue visible en el código fuente. No pongas contraseñas ahí.

## 30. Fórmulas matemáticas

### En línea

**Código:**

```markdown
El teorema dice que $a^2 + b^2 = c^2$.
```

**Resultado:**

El teorema dice que $a^2 + b^2 = c^2$.

### En bloque

**Código:**

```markdown
$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

**Resultado:**

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

También podés usar un bloque de código con el lenguaje `math`.

## 31. Diagramas Mermaid

### Flujo

**Código:**

````markdown
```mermaid
flowchart LR
    A[Editar] --> B[git add]
    B --> C[git commit]
    C --> D{¿Listo?}
    D -->|Sí| E[git push]
    D -->|No| A
```
````

**Resultado:**

```mermaid
flowchart LR
    A[Editar] --> B[git add]
    B --> C[git commit]
    C --> D{¿Listo?}
    D -->|Sí| E[git push]
    D -->|No| A
```

### Ramas de Git

**Código:**

````markdown
```mermaid
gitGraph
    commit
    branch desarrollo
    checkout desarrollo
    commit
    commit
    checkout main
    merge desarrollo
```
````

**Resultado:**

```mermaid
gitGraph
    commit
    branch desarrollo
    checkout desarrollo
    commit
    commit
    checkout main
    merge desarrollo
```

### Secuencia

**Código:**

````markdown
```mermaid
sequenceDiagram
    Cliente->>Servidor: Solicitud
    Servidor-->>Cliente: Respuesta
```
````

**Resultado:**

```mermaid
sequenceDiagram
    Cliente->>Servidor: Solicitud
    Servidor-->>Cliente: Respuesta
```

Mermaid también ofrece `classDiagram`, `stateDiagram-v2`, `erDiagram`, `gantt` y `pie`.

## 32. Mapas y modelos 3D

### Mapa con GeoJSON

GitHub también acepta `topojson`. Las coordenadas van en orden longitud, latitud.

**Código:**

````markdown
```geojson
{
  "type": "Feature",
  "properties": { "name": "Asunción" },
  "geometry": { "type": "Point", "coordinates": [-57.5759, -25.2637] }
}
```
````

**Resultado:**

```geojson
{
  "type": "Feature",
  "properties": { "name": "Asunción" },
  "geometry": { "type": "Point", "coordinates": [-57.5759, -25.2637] }
}
```

### Modelo 3D con STL

**Código:**

````markdown
```stl
solid triangulo
  facet normal 0 0 1
    outer loop
      vertex 0 0 0
      vertex 10 0 0
      vertex 0 10 0
    endloop
  endfacet
endsolid triangulo
```
````

**Resultado:**

```stl
solid triangulo
  facet normal 0 0 1
    outer loop
      vertex 0 0 0
      vertex 10 0 0
      vertex 0 10 0
    endloop
  endfacet
endsolid triangulo
```

## 33. Insignias

Son imágenes generadas por un servicio externo, como shields.io.

**Código:**

```markdown
![Licencia](https://img.shields.io/badge/licencia-MIT-green)
![Versión](https://img.shields.io/badge/version-1.0.0-blue)
```

**Resultado:**

![Licencia](https://img.shields.io/badge/licencia-MIT-green)
![Versión](https://img.shields.io/badge/version-1.0.0-blue)

## 34. Funciones de issues y pull requests

Estas funciones dependen de la conversación en GitHub, por eso el resultado se describe.

| Función | Se escribe | Resultado |
| --- | --- | --- |
| Cerrar un issue | `Closes #10`, `Fixes #10` o `Resolves #10` | El issue se cierra al fusionar el PR en la rama predeterminada |
| Referencia corta | `GH-10` | Enlace al issue o PR 10 |
| Commit | `a5c3785ed8d6a35868bc169f07e40e889087fd2e` | Enlace con el hash abreviado |
| Commit de otro repositorio | `usuario/repositorio@hash` | Enlace al commit |
| Color | `` `#0969DA` `` | El código con una muestra del color |
| Fragmento de código | Enlace permanente a líneas de un archivo | Vista previa del código, en el mismo repositorio |

### Sugerir un cambio en una revisión

**Código:**

````markdown
```suggestion
const total = precio * cantidad;
```
````

**Resultado:** en un comentario sobre una línea del PR, aparece un cambio que el autor puede aplicar con un botón.

## 35. Lo que GitHub no soporta

| Se intenta | Qué pasa | Alternativa |
| --- | --- | --- |
| `==resaltado==` | Se ve literal | **Negrita** o una alerta |
| `<span style="color:red">` | GitHub elimina el estilo | Bloque `diff`, emoji o insignia |
| `<script>`, `<style>`, `<iframe>` | No se ejecutan | Imagen con enlace |
| `target="_blank"` | GitHub lo elimina | Ninguna |
| `[TOC]` | Se ve literal | Índice manual o el menú de esquema del archivo |
| `H~2~O` y `x^2^` | No crean subíndice ni superíndice | `<sub>` y `<sup>` |

## 36. Resumen rápido

| Quiero | Escribo |
| --- | --- |
| Encabezado | `# Título` |
| Negrita | `**texto**` |
| Cursiva | `*texto*` |
| Tachado | `~~texto~~` |
| Código | `` `codigo` `` |
| Enlace | `[texto](url)` |
| Imagen | `![alt](url)` |
| Lista | `- item` |
| Lista numerada | `1. item` |
| Tarea | `- [ ] tarea` |
| Cita | `> texto` |
| Alerta | `> [!NOTE]` |
| Nota al pie | `texto[^1]` |
| Línea horizontal | `---` |
| Emoji | `:rocket:` |
| Fórmula | `$x^2$` |
| Comentario oculto | `<!-- texto -->` |
