# Guía definitiva: NotebookLM para capítulos, prompts y Audio Overview

Esta guía está pensada para usar **NotebookLM** cuando el libro, PDF, documento o capítulo **ya está cargado como fuente** dentro del notebook.

El enfoque correcto no es decirle “te paso el texto del capítulo”, porque NotebookLM ya tiene acceso a las fuentes. El enfoque correcto es pedirle que trabaje **sobre las fuentes cargadas**, indicando capítulo, tema, fuente o rango cuando haga falta.

---

## 1. Objetivo

Convertir cada capítulo en una experiencia de estudio dentro de NotebookLM:

1. Estructura clara del capítulo.
2. Resumen ejecutivo.
3. Mapa mental.
4. Ideas tipo Deepstash.
5. Preguntas de reflexión.
6. Guion o instrucciones para Audio Overview.
7. Audio generado desde el panel Studio.
8. Interacción posterior con el chat o con el modo interactivo del audio.

---

## 2. Cómo organizar NotebookLM antes de usar prompts

NotebookLM funciona mejor cuando las fuentes están bien organizadas.

### Opción recomendada: un notebook por libro

Crear un notebook por cada libro o documento largo.

Ejemplo:

```text
Notebook: The Psychology of Money
Fuentes:
- Libro completo en PDF
- Notas personales
- Resumen externo, si existe
```

Sirve cuando querés estudiar el libro completo y navegar capítulo por capítulo.

### Opción más precisa: un notebook por capítulo

Crear un notebook separado por capítulo.

Ejemplo:

```text
Notebook: Psychology of Money - Capítulo 1
Fuentes:
- Capítulo 1 en PDF, TXT, Google Doc o copia separada
- Notas propias del capítulo
```

Esta opción es mejor para generar **Audio Overview específico por capítulo**, porque evita que NotebookLM mezcle ideas de otros capítulos.

### Opción intermedia: libro completo + prompts por capítulo

Usar un solo notebook con el libro completo y pedirle explícitamente:

```text
Trabaja únicamente con el capítulo 3 de las fuentes cargadas.
No uses otros capítulos salvo para contexto mínimo.
```

Esta opción es práctica, pero menos controlada.

---

## 3. Dónde poner cada prompt en NotebookLM

Hay tres lugares principales donde usar prompts.

### 3.1 Chat del notebook

Usar el chat para:

- Pedir estructura del capítulo.
- Pedir resumen ejecutivo.
- Pedir ideas tipo Deepstash.
- Pedir preguntas de estudio.
- Pedir explicación aplicada.
- Pedir que cite de qué fuente sale cada idea.

Dónde va:

```text
NotebookLM → abrir notebook → panel de chat → escribir prompt
```

### 3.2 Studio / Audio Overview

Usar Studio para generar audio.

Dónde va:

```text
NotebookLM → panel Studio → Audio Overview / Resumen de audio → Personalizar / petición personalizada
```

Ahí se coloca un prompt corto que le dice al audio:

- En qué capítulo enfocarse.
- Qué nivel de profundidad usar.
- Qué tono debe tener.
- Qué debe evitar.
- Si debe sonar como resumen, debate, crítica o conversación.

### 3.3 Notas del notebook

Usar notas para guardar outputs útiles:

- Estructura validada del capítulo.
- Lista de ideas principales.
- Preguntas frecuentes.
- Glosario.
- Guion deseado para audio.

Dónde va:

```text
NotebookLM → crear nota → pegar o guardar la estructura generada
```

Uso recomendado:

1. Pedís estructura en el chat.
2. Revisás si está bien.
3. Guardás esa estructura como nota.
4. Luego usás esa nota como referencia para pedir el Audio Overview.

---

## 4. Flujo ideal para trabajar cada capítulo

### Paso 1: cargar fuentes

Cargá el libro, documento o capítulo en NotebookLM.

Mejor práctica:

- Si querés audio por capítulo, cargá cada capítulo como fuente separada.
- Nombrá las fuentes de forma clara.

Ejemplo:

```text
Fuente 01 - Capítulo 1 - La trampa del comportamiento.pdf
Fuente 02 - Capítulo 2 - Riesgo y recompensa.pdf
Fuente 03 - Capítulo 3 - Decisiones bajo incertidumbre.pdf
```

---

### Paso 2: pedir mapa del capítulo en el chat

Usar el chat del notebook.

```text
Usando únicamente las fuentes cargadas en este notebook, trabaja sobre el capítulo [NOMBRE O NÚMERO DEL CAPÍTULO].

Quiero una guía de estudio clara y útil.

Devuelve:

1. Título del capítulo.
2. Idea central en una frase.
3. Problema principal que aborda.
4. Resumen ejecutivo en 6 a 10 bullets.
5. Mapa del capítulo en orden lógico.
6. Conceptos clave.
7. Puntos contraintuitivos o fáciles de pasar por alto.
8. Aplicación práctica.
9. Preguntas de reflexión.
10. Qué conviene escuchar o estudiar después.

Reglas:
- No uses información fuera de las fuentes cargadas.
- Si el capítulo no está claramente identificado, decímelo antes de responder.
- Cuando sea posible, apoyá las ideas con citas o referencias a la fuente.
- No hagas un resumen genérico: explicá por qué importa.
```

---

### Paso 3: pedir ideas tipo Deepstash

Usar el chat del notebook después del mapa.

```text
Usando el capítulo [NOMBRE O NÚMERO] de las fuentes cargadas, genera entre 7 y 12 ideas tipo Deepstash.

Cada idea debe tener:

- Título atractivo y no genérico.
- Subtítulo breve.
- Idea en corto.
- Qué está diciendo el autor.
- Por qué importa.
- 3 a 5 puntos clave.
- Cómo usarlo en la práctica.
- Pregunta para pensar.

Estilo:
- Claro.
- Curioso.
- Aplicable.
- Sin sonar académico.
- Cada idea debe poder leerse sola.

Importante:
- No digas “el texto dice” de forma vaga.
- Usá solo las fuentes cargadas.
- Si una idea requiere inferencia, marcala como interpretación.
```

---

### Paso 4: guardar una nota de control

Después de obtener una buena estructura, crear una nota llamada:

```text
Guía del capítulo [N]
```

Contenido recomendado de la nota:

```markdown
# Guía del capítulo [N]

## Idea central
...

## Mapa del capítulo
...

## Ideas principales
...

## Enfoque deseado para Audio Overview
...
```

Esto ayuda a mantener consistencia si después generás audio, cuestionarios, fichas o debates.

---

## 5. Prompts para Audio Overview en NotebookLM

El Audio Overview se genera desde **Studio**, no desde el chat común.

Ruta:

```text
NotebookLM → Studio → Audio Overview / Resumen de audio → Personalizar → petición personalizada
```

NotebookLM permite indicar preferencias para personalizar el audio, por ejemplo foco temático, nivel de conocimiento, idioma, formato y duración.

---

## 6. Prompt base para Audio Overview por capítulo

Pegar este prompt en la petición personalizada del Audio Overview.

```text
Genera el resumen de audio usando únicamente el capítulo [NOMBRE O NÚMERO DEL CAPÍTULO] de las fuentes cargadas en este notebook.

Quiero que el audio funcione como una explicación clara para alguien que quiere entender, recordar y aplicar el capítulo.

Enfoque del audio:
- Explicar cuál es el problema central del capítulo.
- Presentar las ideas principales en orden lógico.
- Conectar los conceptos entre sí.
- Destacar 3 a 5 aprendizajes que valga la pena recordar.
- Incluir ejemplos o aplicaciones prácticas cuando estén respaldados por las fuentes.
- Cerrar con una pregunta de reflexión fuerte.

Estilo:
- Conversacional.
- Claro.
- Interesante.
- Sin sonar como una lista.
- Sin exagerar ni inventar opiniones fuera de las fuentes.
- Evitar frases genéricas.

Audiencia:
Una persona que ya cargó el material y quiere entender el capítulo mientras escucha el audio caminando, manejando o repasando.
```

---

## 7. Prompt para Audio Overview corto

Usar cuando querés un audio rápido.

```text
Genera un resumen de audio corto usando únicamente el capítulo [NOMBRE O NÚMERO] de las fuentes cargadas.

Duración deseada: menos de 2 minutos.

Debe cubrir:
- De qué trata el capítulo.
- Cuál es la idea central.
- Tres aprendizajes clave.
- Una aplicación práctica.
- Una pregunta final para pensar.

Estilo:
Claro, directo y conversacional. No lo conviertas en una lista leída; que suene como una explicación natural.
```

---

## 8. Prompt para Audio Overview profundo

Usar cuando querés una conversación más completa.

```text
Genera un Audio Overview detallado sobre el capítulo [NOMBRE O NÚMERO] usando solo las fuentes cargadas.

Quiero una conversación profunda entre presentadores que:

1. Abra con una tensión o pregunta interesante del capítulo.
2. Explique el problema central.
3. Recorra las ideas principales en orden.
4. Conecte conceptos que normalmente se estudian separados.
5. Destaque errores comunes de interpretación.
6. Explique por qué el capítulo importa en la práctica.
7. Cierre con una síntesis memorable y una pregunta de reflexión.

Nivel:
Intermedio. No asumir que el oyente es experto, pero tampoco simplificar demasiado.

Estilo:
Conversación inteligente, clara y dinámica. Evitar relleno, bromas forzadas o comentarios no respaldados por las fuentes.
```

---

## 9. Prompt para Audio Overview aplicado a trabajo, campo o datos

Usar si el contenido es técnico, operativo, ingeniería, fractura, petróleo, datos o sistemas.

```text
Genera el resumen de audio usando únicamente el capítulo [NOMBRE O NÚMERO] de las fuentes cargadas.

Quiero que el enfoque sea aplicado a decisiones reales de trabajo, campo, datos u operación.

Durante el audio, explicá:

- Qué problema técnico o práctico aborda el capítulo.
- Qué mecanismo o lógica causa el fenómeno explicado.
- Qué variables, señales, datos o comportamientos conviene observar.
- Qué errores comunes ayuda a evitar.
- Qué decisión práctica podría mejorar.

Si corresponde, traducí las ideas a:
- Campo: cómo se vería en operación.
- Datos: qué señales mirar.
- Decisión: qué cambiaría en análisis, diseño, diagnóstico o seguimiento.

Estilo:
Claro, concreto y orientado a utilidad. No uses jerga innecesaria. No inventes ejemplos que no estén respaldados por las fuentes.
```

---

## 10. Prompt para que NotebookLM prepare la petición del Audio Overview

Usar este prompt en el chat antes de ir a Studio.

Sirve para que NotebookLM te arme el mejor prompt personalizado para el audio.

```text
Usando el capítulo [NOMBRE O NÚMERO] de las fuentes cargadas, prepará una petición personalizada para generar un Audio Overview en NotebookLM.

La petición debe indicar:
- Qué capítulo usar.
- Qué temas priorizar.
- Qué nivel de profundidad conviene.
- Qué tono debe tener.
- Qué debe evitar.
- Qué pregunta de cierre debería dejar.

Devolveme solo el texto listo para copiar y pegar en Studio → Audio Overview → Personalizar.
```

---

## 11. Cómo interactuar con NotebookLM después del audio

Después de generar el audio, no terminar ahí. Usar el chat para profundizar.

### Preguntas útiles después de escuchar

```text
Del Audio Overview generado para el capítulo [N], extraé las 5 ideas más importantes y conectalas con las fuentes originales.
```

```text
¿Qué partes del capítulo quedaron simplificadas en el audio y conviene revisar directamente en la fuente?
```

```text
Convertí el capítulo [N] en una guía de estudio de 15 minutos con orden de lectura, preguntas y puntos críticos.
```

```text
Haceme un quiz de 10 preguntas sobre el capítulo [N], con respuestas explicadas y referencias a las fuentes.
```

```text
Explicame el concepto más difícil del capítulo [N] con una analogía simple y después con una explicación técnica.
```

---

## 12. Cómo usar el modo interactivo del Audio Overview

NotebookLM permite interactuar con los presentadores de IA en algunos Audio Overviews.

Según la ayuda de Google, el modo interactivo permite unirse a la conversación y pedir más detalles o una explicación alternativa. Actualmente, esta experiencia puede estar limitada y el modo interactivo está disponible solo en inglés.

### Preguntas recomendadas para el modo interactivo

Usar preguntas cortas y específicas.

```text
Can you explain the main idea of this chapter with a practical example?
```

```text
What is the most common mistake people make when interpreting this chapter?
```

```text
Can you connect this idea to a real work decision?
```

```text
What should I remember from this chapter one week from now?
```

```text
Can you explain that again in a simpler way?
```

Para uso en español, si el modo interactivo no responde bien, conviene volver al chat del notebook y preguntar ahí en español.

---

## 13. Formatos de audio disponibles

En Studio, NotebookLM puede ofrecer distintos formatos de audio según disponibilidad:

- **Información detallada:** conversación más profunda entre dos presentadores.
- **Resumen:** versión rápida con puntos clave.
- **Crítica:** evaluación constructiva del material.
- **Debate:** dos perspectivas enfrentadas o comparadas.

Recomendación:

```text
Capítulo complejo → Información detallada
Capítulo corto → Resumen
Documento de diseño/propuesta → Crítica
Tema con posturas opuestas → Debate
```

---

## 14. Checklist para generar buen Audio Overview

Antes de generar el audio, revisar:

- ¿El capítulo está claramente identificado?
- ¿La fuente está cargada y bien nombrada?
- ¿El prompt dice “fuentes cargadas” en vez de “te paso el texto”?
- ¿El prompt limita el audio al capítulo correcto?
- ¿El tono está definido?
- ¿El nivel del oyente está definido?
- ¿El audio debe ser corto, detallado, crítico o debate?
- ¿Se pidió que no invente fuera de las fuentes?
- ¿Se pidió aplicación práctica?
- ¿Se pidió una pregunta final o cierre memorable?

---

## 15. Prompt maestro para trabajar capítulo completo dentro de NotebookLM

Este prompt se usa en el chat del notebook, no en Studio.

```text
Usando únicamente las fuentes cargadas en este notebook, trabajá sobre el capítulo [NOMBRE O NÚMERO DEL CAPÍTULO].

Quiero preparar este capítulo para estudio y Audio Overview.

Entregá:

1. Identificación del capítulo usado.
2. Idea central en una frase.
3. Problema principal.
4. Resumen ejecutivo.
5. Mapa lógico del capítulo.
6. Conceptos clave.
7. Puntos interesantes o contraintuitivos.
8. 7 a 12 ideas tipo Deepstash.
9. Aplicaciones prácticas.
10. Preguntas de reflexión.
11. Prompt personalizado listo para copiar en Studio → Audio Overview → Personalizar.

Reglas:
- No uses información fuera de las fuentes cargadas.
- No digas “te paso el texto”; ya tenés acceso a las fuentes.
- Si hay ambigüedad sobre qué capítulo usar, pedime que aclare el capítulo.
- Cuando sea posible, apoyá las respuestas en citas o referencias de las fuentes.
- Separá claramente lo que está en la fuente de lo que sea interpretación.
```

---

## 16. Plantilla de nota por capítulo

Guardar esto como nota dentro del notebook después de trabajar cada capítulo.

```markdown
# Capítulo [N] - [Título]

## Fuente usada
[Nombre exacto de la fuente cargada]

## Idea central
...

## Problema principal
...

## Resumen ejecutivo
- ...

## Mapa lógico
1. ...
2. ...
3. ...

## Conceptos clave
- ...

## Ideas tipo Deepstash
1. ...
2. ...
3. ...

## Prompt usado para Audio Overview
...

## Preguntas para repasar
- ...
```

---

## 17. Errores comunes

### Error 1: pedir como si NotebookLM no tuviera fuentes

Mal:

```text
Te paso el texto del capítulo...
```

Bien:

```text
Usando las fuentes cargadas en este notebook, trabajá sobre el capítulo 2...
```

---

### Error 2: no limitar el capítulo

Mal:

```text
Haceme un resumen del libro.
```

Bien:

```text
Usá únicamente el capítulo 4. No mezcles ideas de otros capítulos salvo contexto mínimo.
```

---

### Error 3: generar audio sin guía

Mal:

```text
Generar Audio Overview.
```

Bien:

```text
Generá un Audio Overview del capítulo 4, enfocado en el problema central, las 5 ideas clave, aplicación práctica y cierre con pregunta de reflexión.
```

---

### Error 4: esperar que el audio sea perfecto

Los resúmenes de audio son generados por IA y pueden contener errores o simplificaciones. Después de escucharlo, conviene preguntarle al chat:

```text
¿Qué partes del Audio Overview podrían estar demasiado simplificadas comparadas con las fuentes?
```

---

## 18. Flujo final recomendado

```text
1. Crear notebook por libro o capítulo.
2. Cargar fuentes con nombres claros.
3. En chat: generar estructura del capítulo.
4. Guardar estructura como nota.
5. En chat: generar ideas tipo Deepstash.
6. En chat: pedir prompt personalizado para Audio Overview.
7. En Studio: pegar prompt en Audio Overview → Personalizar.
8. Generar audio.
9. Escuchar y tomar notas.
10. Volver al chat para profundizar, quiz o repaso.
```

---

## 19. Recomendación práctica

Para máxima calidad de audio por capítulo:

```text
Un notebook por capítulo + fuente bien nombrada + prompt personalizado en Studio
```

Para velocidad:

```text
Un notebook por libro completo + pedir explícitamente el capítulo en cada prompt
```

Para estudio profundo:

```text
Estructura → nota → ideas → audio → quiz → repaso
```

---

## 20. Referencias útiles

- Ayuda oficial de NotebookLM sobre Audio Overview: https://support.google.com/gemininotebook/answer/16212820?hl=es
- NotebookLM indica que los Audio Overviews se generan desde el panel Studio y pueden personalizarse con una petición.
- Los audios pueden generarse en múltiples idiomas, según disponibilidad y configuración de cuenta.
- El modo interactivo permite hacer preguntas por voz a los presentadores, pero puede estar limitado y actualmente está disponible solo en inglés.
