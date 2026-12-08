---
title: Cómo lograr que su consultorio aparezca en las respuestas de ChatGPT, Claude, Gemini y Perplexity
description: 'No hay formulario que enviar ni posición que comprar. Lo que sí hay: cuatro configuraciones de rastreadores que revisar, los datos que pregunta un paciente escritos como texto y una prueba mensual que usted mismo puede hacer.'
pubDate: 2027-03-22T00:00:00.000Z
pillar: websites
targetKeyword: como hacer que la ia recomiende mi consultorio
author: Pasadena Works
tags:
  - busqueda con ia
  - seo local
draft: false
locale: es
translationKey: show-up-in-ai-answers
slug: como-aparecer-en-las-respuestas-de-los-asistentes-de-ia
---

> **En resumen** — Nadie puede inscribir un consultorio en un asistente y nadie puede comprar un lugar en sus respuestas, de modo que cualquier propuesta que insinúe lo contrario describe un producto que no existe. El trabajo práctico tiene tres partes. Primero, confirme que el rastreador de búsqueda de cada asistente tenga permiso para leer su sitio, porque cada empresa documenta uno distinto. Segundo, escriba los datos por los que un paciente pregunta de verdad, como los planes que acepta y si está recibiendo pacientes nuevos, como texto en una página pública y no dentro de un PDF o del portal del paciente. Tercero, hágales a los asistentes las preguntas de sus pacientes una vez al mes, porque las fuentes que citan le indican qué corregir a continuación.

Entradas anteriores de este blog explicaron [por qué un consultorio falta en la respuesta de un asistente](/es/blog/por-que-chatgpt-no-encuentra-su-consultorio/), [qué cambiaron los Resúmenes de IA (AI Overviews) de Google](/es/blog/que-cambiaron-los-resumenes-de-ia-para-su-consultorio/) y [qué búsquedas valieron alguna vez una visita](/es/blog/respuestas-sin-clic-que-significa-para-usted/). Esta es la lista de verificación que se desprende de ellas, escrita para la persona del consultorio que de verdad se sentará a hacerla, ya sea el dueño, el gerente de la oficina o quien se ocupa del sitio web.

## Revise las cuatro configuraciones de rastreadores, una empresa a la vez

Cada uno de los cuatro asistentes lee la web mediante un rastreador con nombre propio, y cada empresa separa el rastreador que encuentra páginas para las respuestas del que recopila material para el entrenamiento. La distinción importa porque una regla escrita para mantener su sitio fuera del entrenamiento puede, si se redacta sin cuidado, dejarlo también fuera de las respuestas.

**OpenAI** documenta que `OAI-SearchBot` muestra sitios web en las funciones de búsqueda de ChatGPT, y que los sitios que se excluyan de él "no se mostrarán en las respuestas de búsqueda de ChatGPT", mientras que su rastreador de entrenamiento, `GPTBot`, se controla con una regla aparte.

**Anthropic** documenta `Claude-SearchBot` como el rastreador que mejora los resultados de búsqueda de Claude, y advierte que bloquearlo puede hacer que un sitio aparezca con menos frecuencia y menos exactitud en ellos; `ClaudeBot`, que recopila material que puede usarse para el entrenamiento, vuelve a ser una configuración aparte.

**Perplexity** documenta `PerplexityBot` como el rastreador que muestra y enlaza sitios web en sus resultados, y afirma que no se usa para recopilar material destinado a entrenar modelos de IA.

**Google** es la excepción, y la que más se malinterpreta. Bloquear `Google-Extended` en `robots.txt` limita el uso que se hace de su contenido en ciertos productos de IA de Google, pero Google afirma que "no afecta la inclusión de un sitio en la Búsqueda", lo cual abarca los Resúmenes de IA y el Modo IA. Estos dos se rigen en cambio por una configuración de Search Console llamada control de IA generativa de la Búsqueda (Search generative AI control), que incluye todos los sitios de forma predeterminada; vale la pena abrirla una vez para confirmar que nadie la desactivó.

Abra `sudominio.com/robots.txt`, busque cada uno de esos nombres y decida deliberadamente a cuáles les da permiso; para la mayoría de los consultorios, la respuesta sensata es permitir todos los rastreadores de búsqueda y decidir sobre los de entrenamiento por separado, con los criterios que usted prefiera.

## Escriba lo que un paciente pregunta de verdad

Un asistente al que se le pide "un dentista pediátrico en Arcadia que acepte Delta Dental" solo puede responder a partir de las páginas que logra leer, y la información por la que más preguntan los pacientes es precisamente la que los consultorios suelen guardar donde un asistente no llega.

La lista de planes de seguro que usted acepta suele ser un gráfico de logotipos o una línea en un paquete de admisión descargable, y las instrucciones para pacientes nuevos a menudo quedan detrás del inicio de sesión del portal del paciente, mientras que la especialidad de un profesional clínico y su afiliación hospitalaria quizá aparezcan solo en el pie de una foto. Como un asistente no puede citar nada de eso, ponga cada uno de estos datos en una página pública, como una oración sencilla:

- **Los planes que acepta**, por su nombre, junto con lo que debe hacer un paciente si el suyo no figura en la lista.
- **Si cada profesional clínico está recibiendo pacientes nuevos**, y cómo reserva una cita un paciente nuevo, porque esta es la pregunta que con más frecuencia termina en una llamada telefónica.
- **La especialidad y las credenciales de cada profesional clínico**, escritas como las formularía un paciente, por ejemplo "dentista pediátrico certificado por la junta", y no solo como una abreviatura después de un nombre.
- **Los idiomas que de verdad hablan sus profesionales clínicos y el personal de recepción**, declarados solo si es cierto y está al día, ya que un paciente que dependa de ello llegará esperándolo.
- **Su horario, dirección, estacionamiento y las ciudades de donde vienen sus pacientes**, escritos como oraciones y no transmitidos únicamente mediante un mapa incrustado.

Después contraste esos datos con los demás lugares donde un asistente puede leer sobre usted: su Perfil de Negocio de Google, el directorio de proveedores de cada aseguradora con la que tiene contrato y los registros de sus profesionales clínicos en el [NPI Registry](https://npiregistry.cms.hhs.gov/) público. El directorio de una aseguradora que todavía incluye a un profesional que se fue hace dos años contradice su sitio web, y un asistente que encuentra dos versiones de la verdad no tiene un buen motivo para repetir ninguna de las dos.

## Omita lo que Google dice que no necesita

La guía de Google sobre sus funciones de IA se actualizó por última vez en diciembre de 2026, y ahora incluye una lista de cosas que los dueños de sitios pueden pasar por alto. Afirma que "no es necesario crear nuevos archivos legibles por máquina, archivos de texto para IA, marcado ni Markdown para aparecer en la Búsqueda de Google", que "los datos estructurados no son obligatorios para la búsqueda con IA generativa" y que "no hay ningún requisito de dividir el contenido en piezas diminutas" para que los sistemas de IA lo entiendan.

Esa guía se refiere a Google y no a todos los asistentes, porque Google solo documenta a Google. Aun así, es la postura publicada más clara de la que se dispone, y contradice buena parte de lo que hoy se vende a los consultorios con la etiqueta de optimización para IA. Si un proveedor le dice que se requiere un archivo especial, pregúntele dónde está escrito ese requisito, y fíjese en si la respuesta es una página de documentación o un tono seguro.

## Haga la misma prueba cada mes

Nada de esto se puede verificar mirando su propio sitio, porque el resultado depende de lo que un asistente hace con él, de modo que preguntar es la única comprobación confiable.

Anote cinco preguntas que haría un paciente real, con las palabras del propio paciente: "dentista cerca de Pasadena que acepte Cigna", "oftalmólogo en Alhambra que reciba pacientes nuevos", y así sucesivamente. Hágale a cada asistente esas mismas preguntas el primer lunes de cada mes, y registre qué consultorios nombra y, lo que resulta más útil, qué páginas cita. Una cita que apunta a un directorio de aseguradora desactualizado le dice exactamente qué corrección solicitar, y un competidor nombrado todos los meses le dice qué páginas conviene leer.

Espere que los resultados varíen, ya que la misma pregunta hecha dos veces puede producir respuestas distintas que se apoyan en fuentes distintas. Nadie puede garantizarle un lugar en esas respuestas, y quien le ofrezca una garantía o no entiende el mecanismo o cuenta con que usted no lo entienda. La meta realista es ser uno de los consultorios que un asistente podría nombrar razonablemente, y después ser nombrado una parte del tiempo.

## Qué hacer esta semana

Revise `robots.txt` en busca de los nombres de rastreadores mencionados arriba, y confirme en Search Console que el control de IA generativa esté configurado para incluir su sitio. Ponga los planes que acepta y su disponibilidad para pacientes nuevos en oraciones sencillas en una página pública, y pida una corrección al directorio de aseguradora que esté más desactualizado. Después anote sus cinco preguntas y hágalas, lo cual no cuesta nada y le dirá más que la mayoría de los informes sobre el tema.

Si prefiere que alguien revise todo esto por usted y le diga con honestidad qué vale la pena corregir, eso forma parte de lo que cubre [conseguir más pacientes](/es/servicios/sitios-web/).

**Fuentes:** [Central de la Búsqueda de Google, Cómo optimizar tu sitio web para las funciones potenciadas por IA generativa en la Búsqueda de Google](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide?hl=es-419) · [Google Search Central, Controlling how your content is used for generative AI at Google](https://developers.google.com/search/docs/fundamentals/gen-ai-controls?hl=en) · [Ayuda de Search Console, Search generative AI control](https://support.google.com/webmasters/answer/16908024?hl=en) · [OpenAI, Overview of OpenAI crawlers](https://developers.openai.com/api/docs/bots) · [Anthropic, Does Anthropic crawl data from the web?](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) · [Perplexity, Perplexity crawlers](https://docs.perplexity.ai/guides/bots) · [CMS, NPI Registry](https://npiregistry.cms.hhs.gov/)
