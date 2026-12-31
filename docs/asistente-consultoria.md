# Asistente de WhatsApp de la consultoría, fase por fase

**Objetivo:** que quien encaja agende la llamada y que Carlos llegue a ella sabiendo ya si es un cliente potencial. **Estado:** diseño pendiente de aprobar; no está montado.

| Fase | Qué hace el asistente | Pasa a la siguiente cuando |
|---|---|---|
| **1. Entra** | Saluda, dice que es el asistente virtual de Carlos y hace 2 preguntas | Tiene empresa, o quiere montarla en serio |
| **2. Agenda** | Manda el enlace del calendario | Elige día y hora |
| **3. Prepara la llamada** | En las 24-48 horas de antes, saca la información, de una en una | Tiene lo imprescindible |
| **4. Clasifica** | Verde, ámbar o rojo, con el motivo | Siempre: es para Carlos |
| **5. Recuerda** | El día antes y 2 horas antes. Si no puede, ofrece cambiar la hora | Confirma |
| **6. Llamada** | Se calla. Carlos tiene la ficha | Carlos apunta el resultado |
| **7. Propuesta** | Carlos la presenta en 48 horas. El asistente hace el seguimiento | Sí, no o más adelante |

## Fase 1 · Dos preguntas para entrar

**Llega con este mensaje, ya escrito al pulsar el botón:** «Hola Carlos, he visto el vídeo y quiero agendar una llamada».

1. «¡Hola! Soy el asistente virtual de Carlos. Para preparar bien tu llamada, dime: ¿ya tienes tu empresa o quieres montarla?»
2. Según lo que conteste:
   - **Ya la tiene:** «¿Qué es lo que más te preocupa ahora: conseguir clientes, firmar presupuestos o saber lo que ganas?»
   - **Quiere montarla:** «¿Para cuándo quieres empezar, y tienes ya alguna obra a la vista?»

- **Tiene empresa, o quiere montarla en serio:** a la fase 2.
- **Solo tiene curiosidad, sin fecha:** guía gratis, y se le deja la puerta abierta.
- **Particular que quiere una reforma:** se le pasa a Grupo Solaso.
- **Busca que le vendan o le lleven las obras:** se le explica con amabilidad que Carlos ayuda a montar los sistemas en su empresa.
- **Escribe otra cosa:** se le contesta y se vuelve a la primera pregunta.

## Fase 2 · Mensaje para agendar

> «Perfecto. Son 45 minutos por videollamada, gratis. Elige aquí el día y la hora que te vengan bien: [enlace]»

## Fase 3 · Lo que averigua antes de la llamada

> «¡Listo, ya tienes tu llamada! Para que Carlos la aproveche contigo desde el primer minuto, te hago unas preguntas cortas. Puedes contestar con audios.»

**Imprescindible**

1. ¿Qué tipo de obras hacéis y en qué zona?
2. ¿Cuántas personas sois?
3. ¿Cuánto facturáis al año, más o menos?
4. ¿Para cuándo quieres empezar a cambiarlo?

**Si va contestando bien**

5. ¿Cómo os llegan hoy los clientes?
6. De cada diez presupuestos que haces, ¿cuántos firmas?
7. Cuando terminas una obra, ¿sabes lo que has ganado?
8. ¿Has probado ya algo para arreglarlo?
9. ¿Las decisiones las tomas tú o con un socio? Si hay socio, que venga a la llamada.

**Si va a montar su empresa,** se cambian por estas:

1. ¿En qué trabajas ahora y cuántos años llevas en la construcción?
2. ¿Qué tipo de obras quieres hacer y en qué zona?
3. ¿Estás ya dado de alta o tienes la sociedad hecha?
4. ¿Lo montas solo o con alguien?
5. ¿Qué es lo que más te frena?

**Reglas:** una pregunta por mensaje; no repetir lo que ya ha dicho; si deja de contestar, un solo recordatorio; si no quiere decir un dato, se sigue sin él. No da consejos de consultoría ni promete resultados. Si pide hablar con una persona, avisa a Carlos y se calla.

## Fase 4 · Clasificación

| Color | Cuándo | Qué se hace |
|---|---|---|
| **Verde** | Factura, tiene equipo o subcontratas, un problema que sabemos arreglar, decide y quiere empezar pronto | Carlos prepara la llamada y piensa qué programa le encaja |
| **Verde, empieza** | Tiene oficio, fecha y alguna obra a la vista | Carlos prepara la llamada. **Pendiente:** decidir qué programa se le ofrece |
| **Ámbar** | Falta información, no tiene prisa o decide otra persona | Se mantiene la llamada. Carlos pregunta primero lo que falta |
| **Rojo** | Ni tiene empresa ni piensa montarla pronto, busca que le lleven las obras o quiere una reforma | Aviso a Carlos, que decide si la mantiene |

**El asistente nunca anula una llamada por su cuenta:** propone el color y decide Carlos.

**Ficha para Carlos:** quién es, obras y zona, equipo, facturación, qué le preocupa con sus palabras, qué ha probado, quién decide, prisa, color y motivo.

## Fases 5 a 7 · Que no se enfríe

- **No se presenta:** a los 10 minutos, un mensaje con el enlace para cambiar la hora. Al día siguiente, otro, y se para.
- **Tras la llamada:** gracias y fecha de la propuesta.
- **Tras la propuesta:** a los 2 días, si tiene dudas. A los 5, si seguimos o lo dejamos para más adelante. Después, Carlos.
- **Más de 24 horas sin escribirnos:** solo se le puede escribir con plantillas aprobadas por Meta. Hay que prepararlas antes.

## Flujos que hay que crear en el CRM

El asistente contesta cuando le escriben, pero no se entera solo de que alguien ha elegido hora. Estos flujos le dan pie. Hace falta el módulo Flujos en la cuenta.

| Flujo | Cuándo | Mensaje |
|---|---|---|
| **1. Preparar la llamada** | Al dar la cita | «¡Listo, ya tienes tu llamada con Carlos! Para que la aproveches desde el primer minuto, te hago unas preguntas cortas. Puedes contestar con audios. Te conectas aquí: [enlace fijo de Meet]. La primera pregunta: ¿a qué tipo de obras te dedicas, o quieres dedicarte, y en qué zona?» |
| **2. El día antes** | 24 horas antes de la cita | «Mañana hablas con Carlos por videollamada. Ten a mano tus dos últimos presupuestos, si los tienes: ayudan mucho. Te conectas aquí: [enlace fijo de Meet]» |

- **El enlace de la videollamada:** el CRM no lo crea. Se usa una sala fija de Google Meet de Carlos, siempre la misma, y va en los dos mensajes. Carlos da paso a cada persona al entrar.
- El flujo 1 no espera respuesta: lo que conteste lo atiende el asistente, que sigue con las demás preguntas.
- El flujo 2 necesita una plantilla aprobada por Meta, por si han pasado más de 24 horas desde su último mensaje.
- El recordatorio de 2 horas antes ya lo manda el CRM, con botones para confirmar o cambiar la hora.
- Quien reserva con menos de 24 horas no recibe el aviso del día antes. El CRM deja reservar con solo 2 horas de margen.

## Qué se mira cada semana

Escriben → agendan → contestan las preguntas → se presentan → reciben propuesta → firman.

## Lo que ya está creado en el CRM (29/12/2026, todo apagado)

Esta lista manda sobre la sección anterior de flujos.

**Seis flujos en borrador:**
1. Al reservar: preguntas para la llamada.
2. El día antes (24 h): prepara la llamada.
3. Una hora después: tarea para apuntar cómo fue.
4. Al día siguiente: qué tal la llamada.
5. No vino a la llamada (se mete a mano).
6. Propuesta enviada: seguimiento a los dos días (se mete a mano).

**Plantillas:** 11 en el borrador del CRM, que es su máximo. Se mandan a Meta cuando esté conectado el número nuevo. `guia_gratis` no se usa hasta que la web esté publicada.

**Segunda tanda** (se añade cuando la primera esté en Meta; la necesitan los flujos 2, 5 y 6):

- **El día antes de la llamada** (`manana_llamada`, aviso): "Hola {{1}}, te escribe el asistente de Carlos Vizhñay. Mañana tienes tu llamada con Carlos por videollamada. Ten a mano tus dos últimos presupuestos, si los tienes: ayudan mucho. Si no puedes venir, dímelo y la cambiamos."
- **No vino a la llamada** (`no_vino_llamada`, aviso): "Hola {{1}}, te escribe el asistente de Carlos Vizhñay. Teníamos una llamada con Carlos y no hemos podido hablar contigo. ¿Quieres que busquemos otro día?" Botones: Quiero otra fecha, Ahora no.
- **Seguimiento de la propuesta** (`seguimiento_propuesta`, comercial): "Hola {{1}}, te escribe el equipo de Carlos Vizhñay. Hace un par de días te mandamos la propuesta para trabajar juntos. ¿Has podido verla? Si tienes alguna duda, contéstame por aquí y Carlos te la resuelve." Botones: Tengo una duda, Quiero hablarlo, No me escribáis más.
