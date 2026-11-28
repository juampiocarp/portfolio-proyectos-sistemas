# Landing page para Meridian Agencia Creativa

## Resumen

Diseño y desarrollo de la landing page institucional y comercial de **Meridian Agencia Creativa**. El sitio presenta la propuesta de la agencia, sus servicios y modalidades de contratación, comunica su forma de trabajo y facilita el contacto de potenciales clientes.

**Sitio publicado:** [meridianagenciacreativa.com](https://meridianagenciacreativa.com/)

## Objetivo

Contar con un canal digital que permita:

- Presentar los servicios de la agencia, tanto mediante propuestas estandarizadas como planes personalizados.
- Mostrar clientes que trabajan o trabajaron con la agencia y compartir reseñas y testimonios.
- Explicar cómo trabaja la agencia, sus etapas y procesos.
- Dar visibilidad a los integrantes de las distintas áreas y a las responsabilidades de cada uno.
- Facilitar que potenciales clientes contacten a la agencia.

## Funcionalidades y secciones

### Presentación de servicios

Exposición de los servicios de la agencia y de las distintas modalidades de contratación: planes estandarizados y propuestas desarrolladas a medida según las necesidades de cada cliente.

### Clientes y reseñas

Sección destinada a mostrar empresas que trabajan o trabajaron con Meridian y testimonios vinculados con sus experiencias.

### Metodología de trabajo y equipo

Presentación de las etapas del proceso de trabajo de la agencia, junto con los integrantes de cada área y las tareas o responsabilidades asociadas a sus funciones.

### Canales de contacto y llamados a la acción

La versión del sitio revisada incorpora distintos caminos para iniciar una conversación con la agencia:

- **WhatsApp:** enlaces de llamado a la acción que se completan mediante JavaScript con un mensaje precargado y dirigen al canal de atención.
- **Correo electrónico:** se muestra la dirección de contacto y un botón que permite copiarla al portapapeles.
- **Instagram y LinkedIn:** enlaces a los perfiles de la agencia.
- **Navegación interna:** enlaces que desplazan a distintas secciones de la misma página.

**Nota sobre el formulario:** al revisar el ZIP exportado para Hostinger no se encontraron etiquetas `<form>`, campos `<input>`, `<textarea>` ni controles de envío. Tampoco aparecen enlaces `mailto:`. Por lo tanto, esta copia del código no permite confirmar un formulario que envíe datos a WhatsApp ni un enlace de correo que abra directamente un email. La funcionalidad comprobable en el material analizado es la preparación de mensajes para los enlaces de WhatsApp y la copia de la dirección de correo. Si existió otra versión con formulario, se deberá revisar ese archivo antes de documentarla como parte de esta implementación.

## Diseño y coherencia de marca

El diseño se trabajó en conjunto con el área de Marketing para mantener la identidad visual de Meridian. Se tuvieron en cuenta los colores institucionales, las tipografías, la composición, el estilo gráfico y los criterios estéticos que la agencia busca transmitir.

Las decisiones visuales se fueron ajustando durante el proceso para lograr coherencia entre la landing y la comunicación de la marca.

## Proceso de desarrollo y participación

La construcción se realizó con asistencia de **Claude** para la generación del código. La participación incluyó:

- Definir el objetivo de la página y las necesidades de comunicación y contacto.
- Determinar la estructura, las secciones y los contenidos que debía incluir el sitio.
- Dar indicaciones sobre el diseño, la presentación visual y los elementos que debían incorporarse o descartarse.
- Trabajar iterativamente con Claude, revisar los resultados y solicitar ajustes hasta alcanzar la versión buscada.
- Coordinar criterios visuales con el área de Marketing para respetar el branding de la agencia.
- Publicar la página y configurar el dominio y el alojamiento en **Hostinger**.

La documentación distingue el uso de IA para generar el código de las decisiones de estructura, contenido, diseño y revisión realizadas durante el proyecto. No atribuye al autor la escritura manual de todo el código.

## Tecnologías y herramientas verificadas

El análisis se realizó sobre el ZIP exportado para Hostinger, que contiene un archivo `index.html` y una carpeta de recursos gráficos y multimedia.

- **HTML:** estructura de la página en un archivo `index.html`.
- **CSS:** estilos integrados en dos bloques dentro del documento HTML.
- **JavaScript:** comportamiento e interacciones implementados en un bloque de script integrado.
- **Google Fonts:** carga externa de las familias **Montserrat** y **Space Mono**.
- **APIs del navegador:** uso de eventos del DOM y de `navigator.clipboard.writeText()` para copiar la dirección de correo.
- **Enlaces de WhatsApp:** JavaScript completa los enlaces con mensajes precargados mediante `encodeURIComponent()`.
- **Hostinger:** alojamiento y publicación del sitio.
- **Claude:** asistencia para generar y ajustar el código a partir de instrucciones.

### Frameworks y dependencias

En el paquete analizado no se encontraron:

- `package.json` ni archivos de bloqueo de dependencias.
- Scripts JavaScript externos.
- Referencias identificables a frameworks frontend como React, Vue o Angular.
- Referencias identificables a bibliotecas externas como Bootstrap, Tailwind, jQuery, GSAP o Swiper.

Por lo tanto, la descripción técnica más precisa para esta exportación es **HTML, CSS y JavaScript nativos, con tipografías cargadas desde Google Fonts**. No se asignan versiones de lenguajes, frameworks o bibliotecas que el paquete no declara.

## Resultado

Una landing page publicada que centraliza la presentación comercial de Meridian, muestra su experiencia y metodología, presenta a su equipo y ofrece vías directas para que potenciales clientes contacten a la agencia.

## Evidencia

- [Visitar la landing page de Meridian Agencia Creativa](https://meridianagenciacreativa.com/)

## Evidencias visuales

Las siguientes capturas se obtuvieron directamente de la landing publicada y muestran cuatro secciones representativas del sitio:

### Portada y propuesta de valor

![Portada de Meridian](../evidencias/meridian/01-portada-meridian.png)

### Los tres pilares de la propuesta

![Tres pilares de Meridian](../evidencias/meridian/02-tres-pilares-meridian.png)

### Metodología de trabajo por etapas

![Metodología de trabajo de Meridian](../evidencias/meridian/03-metodologia-etapas-meridian.png)

### Equipo y áreas

![Equipo de Meridian](../evidencias/meridian/04-equipo-meridian.png)

[Ver carpeta con las cuatro capturas](../evidencias/meridian/)

El análisis técnico se realizó sobre el paquete ZIP exportado para Hostinger y se contrastó con la página publicada. El ZIP se utilizó únicamente para inspección y no forma parte del portfolio público.

## Alcance y aclaraciones

Este caso documenta la definición de requerimientos y contenidos, la dirección del diseño mediante indicaciones e iteraciones con Claude, el trabajo de coherencia visual con Marketing y la publicación del sitio en Hostinger. La generación del código se realizó con asistencia de IA, por lo que no se presenta como programación manual íntegra.

Las funcionalidades específicas se describen según el código fuente exportado que fue revisado. Si la página publicada incorpora cambios posteriores que no estén presentes en ese paquete, deberán validarse sobre la versión actual antes de ampliar esta documentación.
