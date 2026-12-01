# PRD — [Nombre de la herramienta]

<!--
El PRD (documento de requisitos del producto) dice qué vas a construir y para quién.
Frases cortas alcanzan. Los "Ej." son de un CRM simple para una agencia: reemplazalos por tu caso.
Si te trabás, pedile a la IA que te entreviste (el prompt está en la guía de la clase 2).
-->

**En una frase:** [Ej.: un CRM que junta los contactos de la web en una planilla y sugiere a quién llamar primero.]

## 1. Problema

Contá qué pasa hoy, no la solución.

- **Qué pasa:** [Ej.: los contactos llegan por formulario, mail y WhatsApp, y se pierden.]
- **A quién le pasa y cada cuánto:** [Ej.: al equipo comercial, unos 15 contactos por semana.]
- **Cuánto cuesta hoy:** [Ej.: 3 horas por semana y un cliente perdido por mes.]
- **Cómo sabremos que funciona:** [Ej.: ningún contacto queda más de 24 horas sin respuesta.]

Antes de construir, las tres tienen que dar "sí":

- [ ] **¿Se repite?** Es una tarea frecuente que se hace siempre igual.
- [ ] **¿Están los datos?** La información existe y se puede conseguir.
- [ ] **¿Se puede verificar?** Hay una forma rápida de saber si el resultado está bien.

## 2. Quién la usa

[Ej.: la persona que atiende los contactos nuevos, a primera hora, desde la compu. Usa Sheets; no programa.]

## 3. Qué hace

Cada función con su prueba: cómo sabés que está lista.

| # | Qué hace | Cómo sé que está lista | ¿Primera versión? |
| --- | --- | --- | --- |
| F1 | [Ej.: guarda cada contacto del formulario en la planilla] | [Aparece una fila nueva con nombre, mail y mensaje] | Sí |
| F2 | [Ej.: clasifica cada contacto con IA] | [En 10 casos de prueba coincide conmigo al menos 8 veces] | Sí |
| F3 | | | |

**Queda afuera:** [Ej.: no manda mails solo; siempre los revisa una persona.]

## 4. Cómo se ve

¿Necesita interfaz o puede correr por detrás y dejar el resultado en una planilla o un mail? [Respuesta]

**Recorrido**, paso a paso:
1. [Ej.: la comercial abre la planilla.]
2. [Ej.: ve los contactos nuevos ordenados por prioridad.]

**Estados de la pantalla principal:**
- Vacía: [qué ve cuando todavía no hay datos]
- Cargando: [qué ve mientras espera]
- Con resultados: [qué se destaca]
- Con error: [qué mensaje ve y qué puede hacer]

**Link a la maqueta o a la app:** [completar cuando exista]

## 5. Datos e IA

- **Qué entra y de dónde:** [Ej.: nombre, mail y mensaje, desde el formulario web.]
- **Qué sale y dónde se guarda:** [Ej.: una fila por contacto en Google Sheets.]
- **Qué hace la IA:** [Ej.: clasifica cada contacto y devuelve prioridad e intención en JSON.]
- **Datos personales:** [Ej.: sí, mails; no se pegan en prompts de prueba.]

## 6. Stack

Se decide conversando con la IA: que proponga opciones y vos elegís.

| Parte | Herramienta |
| --- | --- |
| Interfaz | [Ej.: Lovable, una página HTML o ninguna] |
| Automatización | [Ej.: n8n o Apps Script] |
| IA | [Ej.: API de Claude u OpenAI] |
| Datos | [Ej.: Google Sheets o Supabase] |
| Publicación | [Ej.: Lovable o Netlify] |

## 7. Preguntas abiertas

- [ ] [Ej.: ¿quién revisa los contactos cuando la comercial está de vacaciones?]
