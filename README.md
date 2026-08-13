# Guía definitiva para estructurar capítulos y generar audio overview

Esta guía sirve para convertir cada capítulo de un libro, documento o material técnico en contenido estructurado, ideas tipo Deepstash y un guion de audio overview listo para narración o TTS.

---

## 1. Objetivo del flujo

El objetivo no es solo resumir un capítulo, sino transformarlo en una experiencia de aprendizaje clara, útil y reutilizable.

Cada capítulo debería producir:

1. Una estructura clara del contenido.
2. Un resumen ejecutivo útil.
3. Un mapa mental del capítulo.
4. Una lista de ideas principales tipo Deepstash.
5. Un guion de audio overview de 3 a 6 minutos.
6. Preguntas de reflexión o aplicación práctica.

---

## 2. Flujo recomendado por capítulo

Usar este orden:

1. Leer o extraer el texto completo del capítulo.
2. Estructurar el contenido.
3. Detectar la idea central y el problema principal.
4. Generar un mapa del capítulo.
5. Crear ideas tipo Deepstash.
6. Seleccionar las ideas más fuertes.
7. Generar el guion de audio overview.
8. Convertir el guion a audio con TTS, si corresponde.

---

## 3. Entregables por capítulo

Cada capítulo debería guardar, como mínimo, estos bloques:

```markdown
# [Título del capítulo]

## Idea central
[Una frase clara y memorable]

## Problema principal
[Qué pregunta, tensión o problema aborda el capítulo]

## Resumen ejecutivo
- Punto 1
- Punto 2
- Punto 3

## Mapa del capítulo
1. [Tema] → [Qué explica]
2. [Tema] → [Qué explica]
3. [Tema] → [Qué explica]

## Conceptos clave
- Concepto 1
- Concepto 2
- Concepto 3

## Ideas tipo Deepstash
1. [Idea 1]
2. [Idea 2]
3. [Idea 3]

## Audio overview
[Guion narrativo]

## Preguntas de reflexión
- Pregunta 1
- Pregunta 2
```

---

## 4. Prompt maestro para estructurar un capítulo

Usar este prompt cuando se tiene el texto completo del capítulo.

```text
Actúa como editor educativo y sintetizador de libros.

Voy a pasarte el texto de un capítulo. Quiero que lo estructures de forma clara, útil y atractiva para aprendizaje.

Devuélveme el resultado en este formato:

1. Título sugerido del capítulo
2. Idea central en una frase
3. Problema principal que aborda el capítulo
4. Resumen ejecutivo en 6 a 10 bullets
5. Mapa del capítulo:
   - Tema 1 → qué explica
   - Tema 2 → qué explica
   - Tema 3 → qué explica
6. Conceptos clave que hay que recordar
7. Puntos contraintuitivos o interesantes
8. Aplicación práctica:
   - Cómo se usa esta idea en la vida real
   - Qué error ayuda a evitar
9. Preguntas de reflexión
10. Puente hacia el siguiente capítulo o tema

Estilo:
- Claro
- Directo
- Sin relleno
- Con frases útiles para alguien que quiere aprender, recordar y aplicar el contenido

Texto del capítulo:
[PEGAR AQUÍ EL TEXTO]
```

---

## 5. Prompt para generar ideas tipo Deepstash

Usar este prompt después de estructurar el capítulo, o directamente sobre el texto completo.

```text
Actúa como creador de tarjetas de ideas estilo Deepstash.

A partir del siguiente capítulo, genera entre 7 y 12 ideas independientes.

Cada idea debe tener esta estructura:

Título:
Un título atractivo, curioso y memorable. No uses títulos genéricos.

Subtítulo:
Una frase corta que despierte interés.

Idea en corto:
Una frase contundente que resuma el aprendizaje principal.

Qué está diciendo el autor:
Explica la idea en 2 a 4 frases.

Por qué importa:
Explica la tensión, error común, consecuencia práctica o punto contraintuitivo.

Puntos clave:
- Punto 1
- Punto 2
- Punto 3
- Punto 4

Cómo usarlo:
Una acción concreta, pregunta de diagnóstico o regla práctica.

Pregunta para pensar:
Una pregunta personal o profesional que invite a aplicar la idea.

Reglas:
- No hagas un resumen plano.
- Cada idea debe poder leerse sola.
- Prioriza utilidad, claridad y curiosidad.
- Evita lenguaje académico innecesario.

Texto o estructura del capítulo:
[PEGAR AQUÍ EL CONTENIDO]
```

---

## 6. Prompt para audio overview de cada capítulo

Usar este prompt para convertir la estructura del capítulo en un guion narrativo.

```text
Actúa como guionista de audio educativo.

Voy a pasarte la estructura y/o resumen de un capítulo. Quiero que generes un guion de audio overview, pensado para escucharse como una explicación breve, clara y atractiva.

Objetivo:
Crear un audio de 3 a 6 minutos que le permita al oyente entender de qué trata el capítulo, por qué importa y qué debería llevarse.

Formato del guion:

Título del audio:
[Nombre atractivo del capítulo]

Duración estimada:
[3 a 6 minutos]

Guion:

1. Apertura / gancho
Empieza con una pregunta, tensión o idea fuerte que despierte curiosidad.

2. Contexto rápido
Explica de qué trata el capítulo y qué problema intenta resolver.

3. Desarrollo principal
Resume las ideas centrales en orden lógico:
- Problema
- Conceptos importantes
- Mecanismo o explicación
- Consecuencias prácticas

4. Ideas que vale la pena recordar
Incluye 3 a 5 aprendizajes clave, explicados en lenguaje simple.

5. Aplicación práctica
Explica cómo puede aplicarse esta idea en la vida real, trabajo, decisiones, liderazgo, datos, campo o aprendizaje.

6. Cierre
Termina con una frase memorable y una pregunta de reflexión.

Estilo de narración:
- Conversacional
- Claro
- Sin sonar robótico
- Como si alguien inteligente te estuviera explicando el capítulo mientras manejás o caminás
- Evitar frases como “en conclusión” demasiado repetidas
- Usar transiciones naturales

Importante:
No leas el resumen como una lista. Convertí el contenido en una narración fluida.

Estructura del capítulo:
[PEGAR AQUÍ LA ESTRUCTURA]
```

---

## 7. Prompt combinado: estructura + ideas + audio overview

Este es el prompt más práctico para automatizar el proceso completo.

```text
Actúa como editor educativo, sintetizador de libros y guionista de audio.

Voy a pasarte el texto completo de un capítulo.

Quiero que produzcas tres entregables:

ENTREGABLE 1: Estructura del capítulo

Incluye:
1. Título del capítulo
2. Idea central en una frase
3. Problema principal
4. Resumen ejecutivo en bullets
5. Mapa mental del capítulo
6. Conceptos clave
7. Puntos interesantes o contraintuitivos
8. Aplicación práctica
9. Preguntas de reflexión

ENTREGABLE 2: Ideas tipo Deepstash

Genera entre 7 y 12 ideas independientes.

Cada idea debe incluir:
- Título atractivo
- Subtítulo
- Idea en corto
- Qué está diciendo el autor
- Por qué importa
- Puntos clave
- Cómo usarlo
- Pregunta para pensar

ENTREGABLE 3: Audio overview del capítulo

Genera un guion narrativo de 3 a 6 minutos con esta estructura:

1. Gancho inicial
2. Contexto del capítulo
3. Explicación de las ideas principales
4. Qué debería recordar el oyente
5. Aplicación práctica
6. Cierre memorable con pregunta de reflexión

Estilo:
- Claro
- Conversacional
- Interesante
- Sin tecnicismos innecesarios
- No resumir como lista; narrar como audio
- Pensado para escucharse, no para leerse

Texto del capítulo:
[PEGAR AQUÍ EL CAPÍTULO]
```

---

## 8. Prompt para salida en JSON

Usar este formato si se quiere guardar el resultado en una app, base de datos o bot.

```text
Actúa como procesador de capítulos para una app educativa.

A partir del texto del capítulo, devuelve únicamente JSON válido, sin markdown adicional.

Estructura requerida:

{
  "chapter_title": "",
  "central_idea": "",
  "main_problem": "",
  "executive_summary": [
    "",
    ""
  ],
  "chapter_map": [
    {
      "theme": "",
      "explains": ""
    }
  ],
  "key_concepts": [
    ""
  ],
  "counterintuitive_points": [
    ""
  ],
  "practical_application": {
    "real_world_use": "",
    "mistake_it_avoids": ""
  },
  "ideas": [
    {
      "index": 1,
      "title": "",
      "subtitle": "",
      "one_liner": "",
      "author_point": "",
      "why_it_matters": "",
      "key_points": [
        ""
      ],
      "how_to_use": "",
      "reflection_question": ""
    }
  ],
  "audio_overview": {
    "title": "",
    "estimated_duration": "3-6 minutes",
    "script": ""
  },
  "reflection_questions": [
    ""
  ]
}

Reglas:
- JSON válido.
- No agregues texto fuera del JSON.
- No uses comillas curvas.
- No inventes datos que no estén respaldados por el capítulo.
- Si algo no aparece en el texto, infiérelo solo si es razonable y márcalo de forma prudente.

Texto del capítulo:
[PEGAR AQUÍ EL TEXTO]
```

---

## 9. Versión aplicada a contenido técnico, campo o datos

Usar cuando el capítulo sea técnico, de ingeniería, petróleo, fractura, operaciones, datos o sistemas.

```text
Actúa como sintetizador técnico y traductor de conocimiento a decisiones prácticas.

Voy a pasarte un capítulo técnico. Quiero que lo conviertas en una estructura clara, ideas aplicables y un audio overview.

Además de resumir, quiero que expliques:

1. Qué problema técnico resuelve el capítulo.
2. Qué mecanismo causa el fenómeno explicado.
3. Qué variables, señales o datos conviene observar.
4. Qué errores comunes ayuda a evitar.
5. Qué decisión práctica puede mejorar.
6. Cómo se vería esto en campo, dashboard, análisis o proceso operativo.

Incluye una sección llamada:

Traducción a campo / datos
- Campo: [cómo aparece en operación]
- Datos: [qué señales o parámetros mirar]
- Decisión: [qué decisión informa]

Luego genera:
1. Resumen estructurado
2. 7 a 12 ideas tipo Deepstash
3. Guion de audio overview de 3 a 6 minutos

Estilo:
- Claro
- Técnico pero entendible
- Orientado a decisiones
- Sin jerga innecesaria
- Con foco en utilidad real

Texto del capítulo:
[PEGAR AQUÍ EL TEXTO]
```

---

## 10. Reglas de calidad

Una buena salida debe cumplir esto:

- No debe ser un resumen plano.
- Debe explicar por qué el capítulo importa.
- Debe identificar el problema central.
- Debe mostrar el mecanismo o lógica interna.
- Debe separar ideas principales de detalles secundarios.
- Debe ofrecer aplicación práctica.
- Debe generar títulos con curiosidad, no genéricos.
- El audio debe sonar narrado, no listado.
- El cierre debe dejar una pregunta o idea memorable.

---

## 11. Checklist antes de generar audio

Antes de pasar a TTS, revisar:

- ¿El guion se entiende sin ver el texto original?
- ¿Tiene un gancho inicial claro?
- ¿Evita sonar como una lista?
- ¿Dura entre 3 y 6 minutos?
- ¿Usa frases naturales para escucha?
- ¿Tiene una aplicación práctica?
- ¿Cierra con una idea fuerte o pregunta útil?

---

## 12. Flujo final recomendado

Para cada capítulo:

```text
Capítulo completo
→ estructura
→ ideas tipo Deepstash
→ selección de ideas fuertes
→ audio overview
→ TTS
→ guardar capítulo procesado
```

Si se implementa en una app o bot, conviene guardar por capítulo:

```text
chapter_id
chapter_title
raw_text
structured_summary
ideas[]
audio_script
audio_file_url
created_at
updated_at
```

---

## 13. Siguiente mejora posible

La mejora natural es convertir esta guía en un flujo automatizado:

1. Subir libro o capítulo.
2. Detectar capítulos.
3. Procesar cada capítulo con JSON.
4. Guardar ideas y guion.
5. Generar audio con TTS.
6. Mostrar al usuario botones:
   - Siguiente idea
   - Deep dive
   - Guardar favorita
   - Audio overview
