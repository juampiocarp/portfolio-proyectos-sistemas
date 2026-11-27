# CRM y chatbot para Casa Triulzi

## Resumen

Implementación y configuración de una solución de atención digital para **Casa Triulzi**, comercio dedicado a la venta mayorista y minorista de cajas. El proyecto combinó el relevamiento de necesidades del negocio, la configuración de un CRM y el diseño del flujo de atención automatizada por WhatsApp mediante **Whaticket**.

El asistente virtual, llamado **Trini**, permite orientar las consultas desde el primer contacto, presentar categorías de productos y compartir información y catálogos según la selección de cada persona.

## Objetivo

Ordenar el ingreso de consultas, reducir los tiempos de primera respuesta y facilitar el trabajo del equipo comercial, diferenciando las consultas que pueden resolverse mediante información automatizada de aquellas que requieren atención personalizada.

## Herramientas

- **Whaticket:** plataforma utilizada para la gestión de conversaciones y la configuración del flujo automatizado.
- **Trini:** nombre del asistente virtual configurado para acompañar el primer recorrido de atención por WhatsApp.

## Trabajo realizado

- Relevamiento de las necesidades y de la modalidad de atención del comercio.
- Diseño de la lógica conversacional y de las alternativas del menú.
- Configuración del CRM y del chatbot en Whaticket.
- Organización de las opciones de ingreso según el perfil o tipo de compra.
- Configuración de siete categorías de productos y sus respuestas asociadas.
- Incorporación de mensajes, imágenes y accesos a catálogos.
- Configuración de opciones para volver al menú principal y solicitar atención humana.
- Configuración de la derivación de consultas mayoristas a una línea de WhatsApp específica.

## Flujo y funcionalidades

### 1. Segmentación inicial

El flujo permite orientar a las personas según el tipo de compra que desean realizar:

- Mayorista.
- Minorista.
- Emprendedores.

Esta primera selección organiza el recorrido posterior y permite aplicar criterios de atención diferentes según el tipo de consulta.

### 2. Navegación por categorías

El menú de productos contempla siete categorías:

- Con Visor.
- Gastronomía.
- Mudanzas.
- Archivo.
- Zapatos.
- Forradas.
- Bolsas.

Al seleccionar una categoría, el bot envía automáticamente el contenido informativo correspondiente, que puede incluir texto, imágenes y acceso al catálogo.

### 3. Continuidad y atención humana

El flujo contempla alternativas para volver al menú principal y para solicitar atención personalizada por parte de un vendedor.

En el recorrido mayorista, las consultas se derivan a una línea de WhatsApp específica para que puedan continuar con el equipo comercial.

## Relevamiento y decisiones funcionales

Antes de configurar la solución se relevaron los tipos de compradores, las consultas frecuentes, los recursos disponibles y las condiciones comerciales del negocio.

Entre las reglas y necesidades identificadas se encuentran:

- **Atención minorista:** facilitar el acceso automatizado a la información de productos y precios.
- **Atención mayorista:** derivar la consulta a un vendedor, ya que los precios pueden variar según el volumen y requieren negociación.
- **Condición mayorista:** contemplar un monto mínimo de compra y requisitos de reventa definidos por el negocio.
- **Consultas frecuentes:** prever información sobre envíos, medios de pago, facturación, catálogos y listas de precios.
- **Tono de comunicación:** utilizar un lenguaje cercano y permitir el uso de emojis.
- **Contenido multimedia:** contemplar el envío de catálogos, imágenes de productos y fotografías del local.

El relevamiento también permitió distinguir las necesidades de cada canal y definir cuándo la automatización debía brindar información y cuándo convenía facilitar el contacto con una persona.

## Atención y derivación

La atención personalizada identificada durante el relevamiento estaba a cargo de Laura y Agustina. El flujo automatizado organiza el primer contacto y facilita la continuidad con el equipo cuando la consulta necesita intervención humana.

## Evidencias visuales

Las siguientes capturas corresponden a la configuración y a ejemplos del recorrido conversacional. Se publican con los datos de conexión y los enlaces privados ocultos.

### Configuración del chatbot en Whaticket

Vista de la configuración del asistente y de su mensaje de bienvenida.

![Configuración del chatbot en Whaticket](../evidencias/casa-triulzi/01-configuracion-chatbot-whaticket.webp)

### Menú de categorías de productos

Ejemplo del menú que permite recorrer las categorías disponibles.

![Menú de categorías de productos](../evidencias/casa-triulzi/02-menu-categorias-productos.webp)

### Respuesta automatizada y acceso al catálogo

Ejemplo de una respuesta asociada a una categoría, con imagen de producto y acceso al catálogo.

![Respuesta automatizada con acceso al catálogo](../evidencias/casa-triulzi/03-respuesta-automatizada-catalogo.webp)

## Participación

Participación directa en el relevamiento de necesidades, el diseño de la lógica conversacional y la configuración del CRM y del chatbot en Whaticket. El trabajo abarcó desde la comprensión del problema y la definición del flujo hasta su implementación en la plataforma.

## Alcance y aclaraciones

Este caso describe el relevamiento, el diseño funcional y la configuración de la solución sobre Whaticket. No implica que se haya desarrollado desde cero la plataforma.

La publicación del nombre Casa Triulzi fue autorizada por el cliente. Las capturas fueron revisadas para resguardar números telefónicos, enlaces privados, conversaciones de clientes y otros datos que no resultan necesarios para explicar el trabajo.
