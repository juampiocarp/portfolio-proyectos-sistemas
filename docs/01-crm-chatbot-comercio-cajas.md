# CRM y chatbot para Casa Triulzi

## Resumen

Configuración de una solución de atención digital para **Casa Triulzi**, comercio dedicado a la venta mayorista y minorista de cajas. El trabajo combinó la organización de consultas mediante un CRM con un chatbot para orientar a las personas según el tipo de consulta y facilitar el acceso a la atención humana.

## Objetivo

Ordenar el ingreso de consultas y ofrecer un primer recorrido de atención que permita distinguir las necesidades de compradores mayoristas y minoristas.

## Herramienta utilizada

- **Whaticket:** plataforma utilizada para la gestión de conversaciones y la configuración del flujo de atención automatizada.
- **Trini:** nombre elegido para el asistente virtual, con el objetivo de dar cercanía a la conversación.

## Trabajo realizado

- Configuración del CRM.
- Configuración del chatbot y de su menú inicial.
- Organización de opciones y categorías para orientar las consultas.
- Incorporación de respuestas y recursos informativos.
- Configuración de alternativas para continuar la conversación y solicitar atención humana.

## Funcionalidades documentadas

- Orientación inicial de acuerdo con el tipo de comprador o consulta.
- Menú con distintas categorías.
- Envío de mensajes y recursos informativos, incluyendo imágenes y archivos PDF.
- Posibilidad de retomar el flujo mediante opciones identificadas.
- Derivación a una persona del equipo cuando la consulta requiere atención personalizada.

## Relevamiento y decisiones funcionales

Antes de configurar el flujo se realizó un relevamiento para conocer la forma de atención del comercio, los tipos de compradores, las consultas frecuentes y los recursos disponibles.

A partir de las respuestas se identificaron estas necesidades y reglas de negocio:

- **Primer contacto:** iniciar la conversación con un saludo cercano y presentar a Trini, el asistente virtual.
- **Tono de comunicación:** utilizar un lenguaje cercano y permitir el uso de emojis.
- **Contenido multimedia:** contemplar el envío de catálogos, imágenes de productos y fotografías del local.
- **Segmentación:** diferenciar desde el inicio las consultas de compradores minoristas y mayoristas.
- **Atención minorista:** facilitar el acceso automatizado a la información de precios.
- **Atención mayorista:** orientar la consulta y derivarla a un vendedor, ya que los precios pueden variar según el volumen y requieren negociación.
- **Criterio comercial:** contemplar un monto mínimo de compra y la condición de que el comprador sea revendedor para el canal mayorista.
- **Consultas frecuentes:** prever información sobre envíos, medios de pago, facturación, catálogos y listas de precios.
- **Derivación:** permitir que la persona continúe con atención humana a cargo de Laura y Agustina cuando necesite una respuesta personalizada.

### Consideraciones surgidas del relevamiento

El comercio no contaba con una planilla consolidada de precios diferenciados para ambos canales. Por ese motivo, se distinguió entre la consulta minorista —con acceso automatizado a precios— y la mayorista —con intervención de un vendedor para informar y negociar condiciones—.

Una de las preguntas del relevamiento, referida a la disponibilidad de un archivo de precios para compartir con clientes, no recibió respuesta. Por lo tanto, no se considera un requisito confirmado ni se afirma que se haya implementado una integración con ese tipo de archivo.

El comercio autorizó que se lo mencione como cliente del proyecto. Las responsables de la atención identificadas durante el relevamiento son Laura y Agustina. Se omiten teléfonos, conversaciones privadas, credenciales e información comercial interna que no resulta necesaria para explicar la solución.

## Atención y derivación

Según el relevamiento, la atención de las consultas derivadas del chatbot estaba a cargo de Laura y Agustina. La automatización buscó ordenar el primer contacto y facilitar el paso a una conversación con ellas cuando la consulta requería intervención humana.

## Participación

Participación directa en el relevamiento de necesidades, la configuración del CRM y del chatbot, la organización de las opciones de atención y el armado del flujo conversacional.

## Evidencias

Se adjunta un archivo con tres capturas revisadas del proyecto: la configuración del chatbot en Whaticket, el menú de categorías enviado por WhatsApp y una respuesta automatizada con imagen de producto y acceso al catálogo.

- [Ver o descargar el ZIP con las capturas](../evidencias/casa-triulzi/capturas_linkedin_para_publicar.zip).

En la revisión no se observaron números telefónicos legibles, enlaces de catálogo expuestos ni conversaciones privadas de clientes. La conexión de WhatsApp y el enlace al catálogo aparecen ocultos en las capturas. Las imágenes documentan ejemplos del flujo y no deben interpretarse como una demostración exhaustiva de todas sus funcionalidades.

## Alcance y aclaraciones

Este caso describe las tareas de configuración y organización de la atención digital. No implica que se haya desarrollado desde cero la plataforma Whaticket.

La publicación del nombre Casa Triulzi fue autorizada por el cliente. La documentación mantiene resguardados los datos personales y la información operativa o comercial que no resulta necesaria para explicar el trabajo.
