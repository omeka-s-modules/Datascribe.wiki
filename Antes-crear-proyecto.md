---
Title: Antes de crear un proyecto
---

Antes de crear un proyecto de DataScribe, el contenido del proyecto debe existir en Omeka S como fichas (ítems). DataScribe funciona con fichas y conjuntos de fichas en Omeka S. Usted debe construir conjuntos de datos (datasets) en DataScribe, usando conjuntos de fichas en Omeka S. Los conjuntos de datos de DataScribe están conformados por fichas.

## Crear un recurso de Omeka S

### Conjuntos de fichas

Los conjuntos de datos de DataScribe utilizan conjuntos de fichas de Omeka S existentes como recursos.

Cada conjunto de datos tiene una ficha de transcripción (transcription forms). El usuario deberá crear un conjunto de fichas único para cada tipo de ficha o formulario de transcripción que desee crear. Por ejemplo, si tiene datos con variaciones a lo largo del tiempo --como las listas de mortalidad o el censo de EE. UU-- el usuario deberá crear diferentes conjuntos de fichas para cada variación en el ficha de transcripción que desea capturar.

### Fichas

Es importante que el usuario planifique el diseño y la  construcción de la ficha de registros creada para transcribir los fichas de un conjunto de datos de DataScribe. Para algunos proyectos, la construcción de los registros resulta claro. Otros proyectos, sin embargo, requieren un cuidadoso análisis previo antes de construir la ficha de registros: por ejemplo, para un libro de contabilidad con una página para créditos y otra para deudas ¿es más conveniente capturar cada página como un ítem separado, o hacer que todas las filas formen parte del mismo registro, con un campo adicional para crédito y débito? Una estrategia posible es anticipar qué información va a necesitar en el conjunto de datos resultante y trabajar desde ahí hacia atrás aplicando ingeniería inversa.

### Tipos de Datos compatibles

La interfaz de transcripción de DataScribe es compatible con los siguientes tipos de datos:

- 'image/bmp'
- 'image/gif'
- 'image/jpeg'
- 'image/png'
- 'image/svg+xml'

Las imágenes en formato .tiff o .pdf deben ser convertidas en alguno de los formatos enlistados más arriba.
