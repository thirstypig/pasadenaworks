---
title: 'Usar IA para responder los mensajes de los pacientes sin sonar a robot'
description: 'El tono es la parte fácil. Lo difícil es decidir qué mensajes de pacientes puede responder una máquina, conseguir antes los documentos firmados del proveedor y asegurarse de que todo lo urgente llegue a una persona.'
pubDate: 2027-04-12T00:00:00.000Z
pillar: digitize
targetKeyword: inteligencia artificial para responder mensajes de pacientes
author: Pasadena Works
tags:
  - digitalizar el consultorio
  - inteligencia artificial
draft: false
locale: es
translationKey: ai-customer-enquiries
slug: usar-ia-para-responder-mensajes-de-pacientes
---

> **En resumen** — Antes de automatizar nada, clasifique las llamadas, los mensajes del portal y las consultas por internet de su consultorio en tres grupos: las preguntas que tienen una sola respuesta correcta, las que requieren que alguien del personal revise algo, y todo lo clínico, urgente o que llega de un paciente molesto. Solo el primer grupo resulta seguro para una máquina, y suele representar una parte del total mayor de lo que los dueños esperan. Cualquier herramienta que reciba mensajes de pacientes necesita un proveedor que firme un contrato de socio comercial (BAA) antes de entrar en funcionamiento, el bot no da ningún consejo clínico, y todo lo que pueda ser urgente llega a una persona por una vía que usted haya puesto a prueba.

La queja acerca de las respuestas automatizadas casi siempre se describe como un problema de tono, y el tono es genuinamente la parte de menor consecuencia. Una respuesta que suena algo rígida pero contesta la pregunta es perfectamente aceptable, mientras que una respuesta que suena cálida y le da a un paciente un horario equivocado, o le dice que su plan se acepta cuando no es así, le ha costado una cita y muy posiblemente también una reseña.

El trabajo útil, por lo tanto, ocurre antes de cualquier demostración de un proveedor, cuando se decide qué puede decirles una máquina a sus pacientes, si es que puede decirles algo. Si todavía no ha resuelto en términos más generales dónde tiene cabida la IA en la oficina, [para qué sirve de verdad la IA en la oficina de un consultorio](/es/blog/para-que-sirve-de-verdad-la-ia-en-un-consultorio/) cubre ese terreno; esta entrada trata el caso más acotado de un sistema que responde directamente a los pacientes.

## Primero, clasifique los mensajes

Dedique una hora con su recepción a revisar las últimas cien llamadas, mensajes del portal y consultas recibidas por el sitio web, y coloque cada una en uno de tres grupos, porque esa clasificación inicial determina todo lo que sigue.

**Grupo uno: existe una sola respuesta correcta.** ¿Abren el sábado?, ¿dónde me estaciono?, ¿atienden a niños?, ¿dónde encuentro los formularios para pacientes nuevos?, ¿cómo les envío mis expedientes de mi dentista anterior? Estas preguntas tienen una respuesta que es correcta o incorrecta, su personal ya sabe cuál es, y en muchas oficinas constituyen la mayor parte de lo que interrumpe a la recepción.

**Grupo dos: alguien del personal tiene que revisar algo.** ¿Pueden darme una cita esta semana?, ¿mi plan cubre este procedimiento?, ¿por qué recibí esta factura?, ¿ya llegó mi referencia? Cada una exige a alguien que pueda consultar la agenda, los beneficios del paciente o su cuenta, y un asistente que intente responderlas producirá algo verosímil de lo que nadie se hace responsable. Una pregunta sobre cobertura es el caso más claro, ya que la respuesta honesta depende del plan específico del paciente y no de la lista de aseguradoras que usted acepta.

**Grupo tres: lo clínico, lo urgente o el paciente molesto.** Aquí entran los síntomas, los medicamentos, los resultados de pruebas, la pregunta de si algo necesita verse hoy y cualquier paciente que ya está descontento con usted. Un bot no da absolutamente ningún consejo clínico, ni siquiera uno que suene prudente, porque una frase tranquilizadora dirigida al paciente equivocado es precisamente el error que un consultorio no puede deshacer.

Automatice el primer grupo, dirija el segundo a la persona que puede revisarlo y ponga el tercero frente a una persona de inmediato.

## Construya una vía de escalamiento antes que cualquier otra cosa

La parte del diseño que merece más cuidado no es la de responder sino la del traspaso, porque un sistema que no puede pasarle un mensaje a una persona de forma confiable no debería estar respondiendo a pacientes en primer lugar.

Decida por escrito quién recibe los mensajes escalados durante el horario de atención, quién los recibe fuera de ese horario y con qué rapidez debe responder cada uno. Haga que el sistema entregue el mensaje a una persona siempre que mencione síntomas, dolor, medicamentos, un resultado o cualquier cosa que se parezca a una emergencia, e inclínese claramente hacia el traspaso, ya que el costo de que una persona lea un mensaje que resultó ser rutinario es un minuto, mientras que el costo del error contrario no tiene techo. Todo lo que suene a emergencia debería recibir una respuesta fija y redactada de antemano que le indique al paciente que llame al 911 o acuda a la sala de emergencias más cercana, escrita por un profesional clínico en lugar de generarse de nuevo cada vez.

Después, póngalo a prueba: envíele al sistema una docena de mensajes que su personal haya recibido de verdad, incluidos los incómodos, y confirme que cada uno llega adonde indica el plan escrito. Repita la prueba cada vez que el proveedor publique una actualización, porque el enrutamiento es la parte cuyo cambio un proveedor es menos propenso a mencionar.

## El proveedor firma primero

Cualquier servicio que reciba mensajes de pacientes en nombre de usted, ya sea un servicio de contestación telefónica, un chat en el sitio web, una plataforma de mensajes de texto o el modelo de IA que funciona detrás de cualquiera de ellos, está manejando información de pacientes para el consultorio. Conforme a HIPAA, un proveedor en esa posición es un [socio comercial](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html), y el consultorio necesita un contrato de socio comercial firmado antes de que el servicio entre en funcionamiento, no después de que la prueba piloto haya salido bien.

Suponga desde el primer día que la herramienta maneja información de pacientes, aunque solo pretenda que responda preguntas sobre el estacionamiento, ya que el mensaje que pregunta por el estacionamiento llega con un nombre y un número de teléfono, y el siguiente describe un síntoma. Pregúntele directamente al proveedor si va a firmar, y pregúntele también qué proveedor de IA subyacente procesa los mensajes y si ese arreglo también está cubierto. Un asistente de uso general con un plan ordinario no es un sustituto; el centro de ayuda de OpenAI, por ejemplo, [indica que no ofrece un BAA para ChatGPT Business](https://help.openai.com/en/articles/8660679).

## Construya las respuestas con sus propias palabras

La decisión de implementación más importante tiene que ver con el origen de las respuestas mismas, y el error común consiste en dejar que provengan del conocimiento general que el modelo tiene de los consultorios médicos.

Escriba sus respuestas reales a las preguntas del grupo uno en un solo documento, que cubra su horario real, su dirección y estacionamiento reales, los planes que acepta actualmente, lo que deben traer los pacientes nuevos y los servicios que no ofrece en absoluto. Después haga que el asistente responda *a partir de ese documento* y no a partir de lo que sabe sobre consultorios como el suyo. Esa es la diferencia entre un sistema que dice lo que dice su recepción y un sistema que dice algo meramente razonable sobre odontología, y solo el primero de los dos es seguro para ponerlo frente a los pacientes.

Mantenga ese documento como el único lugar donde viven esos datos, y actualícelo el mismo día en que algo cambie, en particular la lista de planes aceptados, puesto que sirve además como fuente para los textos de su propio sitio web, lo cual es un efecto secundario útil y no una casualidad.

## El tono, en breve

Una vez que el contenido es correcto, el problema del tono se vuelve comparativamente pequeño, y en su mayor parte se resuelve con tres instrucciones sencillas.

Dele dos o tres ejemplos reales de cómo escribe de verdad su recepción, ya que la imitación a partir de muestras concretas funciona bastante mejor que un adjetivo abstracto como "atento". Prohíba el vocabulario que nadie en su oficina usaría, sean cuales sean las palabras concretas que hacen torcer el gesto a su personal. Y mantenga las respuestas breves, porque lo que vuelve reconocible un texto automatizado es la extensión, más que cualquier palabra en particular.

## Diga que es automatizado

Una respuesta automatizada debería decirlo claramente, en una sola frase breve, junto con una indicación de cuándo le dará seguimiento una persona.

El argumento a favor no es solo ético, ya que un paciente que sabe que está leyendo un acuse de recibo automatizado lo lee con indulgencia y espera, mientras que un paciente que cree que lo escribió una persona, y luego nota las costuras, concluye que el consultorio es descuidado o evasivo. La aclaración no le cuesta nada, y le gana a la respuesta un grado de paciencia que de otro modo no habría recibido.

Tenga en cuenta además que todo lo que el sistema afirma constituye una declaración de su consultorio, sujeta al mismo estándar que su sitio web: si promete devolver la llamada dentro de la hora, eso es una promesa; si cita un precio para pacientes que pagan por su cuenta, eso es un precio. La [guía sobre publicidad](https://www.ftc.gov/business-guidance/advertising-marketing) de la FTC exige que las afirmaciones sean veraces y estén respaldadas por pruebas, y ese estándar no se suaviza porque una máquina haya producido la frase.

## Dónde están los límites honestos

No automatice nada cuyo resultado no vaya a examinar después, porque si un sistema responde a los pacientes y nadie lee las transcripciones, en la práctica le ha entregado su recepción a algo que nadie supervisa, y la primera señal de problemas será una queja o una reseña.

Pida a alguien que lea una muestra cada semana durante el primer mes, y después cada vez que el consultorio cambie algo sobre lo que un paciente podría preguntar, ya sea el horario, los proveedores de atención, los planes aceptados o los servicios. La falla característica de estos sistemas no es que suenen robóticos, sino que repiten con seguridad algo que dejó de ser cierto en marzo.

Si prefiere que alguien lo configure con los documentos, el enrutamiento y las pruebas hechos en el orden correcto, eso forma parte de lo que cubre [digitalizar el consultorio](/es/servicios/digitalizacion-del-consultorio/), y a veces la conclusión honesta es que un mejor menú telefónico serviría igual de bien a sus pacientes.

**Fuentes:** [Departamento de Salud y Servicios Humanos de EE. UU., Business Associates](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html) · [Centro de ayuda de OpenAI, Getting a Business Associate Agreement for the OpenAI API](https://help.openai.com/en/articles/8660679) · [Comisión Federal de Comercio, guía sobre publicidad y marketing](https://www.ftc.gov/business-guidance/advertising-marketing)
