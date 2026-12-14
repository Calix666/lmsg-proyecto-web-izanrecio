# lmsg-proyecto-web-izanrecio

Proyecto Web de Lenguajes de Marcas y Sistemas de Gestión de Información (DAM1).

- **Autor:** Izan Recio
- **Tema de la web:** GymLog, una guía de ejercicios de gimnasio para principiantes (técnica, músculos que trabajan y series recomendadas).

## Entregas

| Versión | Tema | Qué se ha añadido |
|---|---|---|
| v2.0-ut2 | HTML y CSS | 8 páginas con cabecera, menú desplegable y pie comunes; 8 ejercicios en tarjetas y tabla resumen; galería, multimedia, formularios de contacto y registro; hoja de estilos con flexbox, grid y diseño para móvil; validación W3C sin errores. |

## Estructura

```
index.html              página de inicio
paginas/                sobre-mi, contenido (ejercicios), galeria, multimedia, contacto, registro y terminos
css/estilos.css         hoja de estilos única
img/                    imágenes propias, favicon e imágenes de los ejercicios
media/                  vídeo y audio propios
docs/validacion/        capturas del validador HTML y CSS del W3C
```

## Herramientas utilizadas

- **Visual Studio Code** con **Live Server** para escribir el código y ver los cambios al guardar.
- **Chrome** y sus herramientas de desarrollo (F12) para revisar el CSS, la consola y el modo móvil.
- **Git**, **GitHub** y **Fork** para el control de versiones (rama `ut2` y etiqueta por tema).
- **Validadores del W3C** para HTML y CSS.

## Tecnologías web

**HTML** es el lenguaje de marcas que define la estructura y el contenido de una página (títulos, párrafos, imágenes, enlaces, formularios). **CSS** es el lenguaje que define su aspecto: colores, fuentes, tamaños y cómo se colocan los elementos.

El **W3C** (World Wide Web Consortium) es la organización que publica los estándares de la web para que todos los navegadores funcionen igual. Algunos de sus estándares son HTML, CSS, SVG, XML y las pautas de accesibilidad WCAG. Hoy HTML lo mantiene el WHATWG como "estándar vivo" junto con el W3C.

**Diferencias entre versiones de HTML:**

| | HTML 4 | XHTML | HTML5 |
|---|---|---|---|
| Base | SGML | XML | Propia (estándar vivo) |
| Sintaxis | Flexible, admite etiquetas sin cerrar | Estricta: todo cerrado y en minúsculas | Flexible pero ordenada |
| Doctype | Largo, con DTD | Largo, con DTD | Corto: `<!DOCTYPE html>` |
| Semántica | Todo con `div` | Igual que HTML 4 | `header`, `nav`, `main`, `article`, `footer`... |
| Multimedia | Necesita plugins (Flash) | Necesita plugins | `video`, `audio` y `svg` nativos |
| Formularios | Tipos básicos | Tipos básicos | `email`, `date`, `range`, `required`, `pattern`... |

**Tres ventajas de usar hojas de estilo en lugar de estilos dentro del HTML:**

1. **Un solo archivo para toda la web:** si cambio un color en `estilos.css` cambia en las 8 páginas a la vez.
2. **Separar contenido y diseño:** el HTML queda más limpio y fácil de leer, y el diseño se puede cambiar sin tocar el contenido.
3. **Menos código y páginas más rápidas:** el navegador descarga el CSS una vez y lo reutiliza en todas las páginas.

## Fuentes de recursos externos

- Icono de mancuerna (galería): [Font Awesome](https://fontawesome.com/), licencia CC BY 4.0.
- GIF del caballo de Muybridge (galería): Wikimedia Commons, dominio público.
- Vídeo de YouTube: canal ScottHermanFitness (insertado, no descargado).
- Mapa: © colaboradores de OpenStreetMap.
- El resto de imágenes, el vídeo y el audio son propios.
