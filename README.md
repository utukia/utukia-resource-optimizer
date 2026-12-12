# Utukia Resource Optimizer

Una habilidad de instrucciones para dar a la IA el contexto que necesita y comprobar la calidad de la respuesta. Esta edición pública portátil toma como base el flujo de trabajo de V1.1.

## Cómo usarla

1. En ChatGPT, si tu cuenta tiene acceso a Habilidades, abre **Complementos → Habilidades → Añadir → Subir desde tu ordenador**. Selecciona el ZIP de la sección **Releases**. Después, menciona la habilidad con `@` si aparece en tu selector.
2. En un entorno Codex que admita habilidades de repositorio, coloca la carpeta `utukia-resource-optimizer` dentro de `.agents/skills/` del repositorio. Usa el selector de habilidades para invocarla.
3. En otro asistente, puedes usar el cuerpo de `SKILL.md` como instrucciones de trabajo.

Esta edición contiene instrucciones en Markdown con metadatos YAML. Puede utilizarse con el modelo disponible en tu entorno. No requiere instalar Python, Ollama ni otros programas para aplicar la pauta. Los contadores, la selección automática de modelos y los límites de uso dependen de la plataforma.

## Ejemplo rápido

> Aplica Utukia Resource Optimizer. Localiza el apartado de devoluciones del manual de una tienda ficticia. Indica el plazo y cita el apartado. Si el manual ofrece dos plazos incompatibles, señala la discrepancia.

La habilidad propone buscar la sección pertinente, conservar su referencia y ampliar la lectura si aparecen excepciones o contradicciones.

## Qué medimos

En una prueba local anterior de la misma pauta, usamos Ollama y Qwen 3.5 2B para resolver cuatro tareas sintéticas. El contexto completo consumió **4.410 tokens** y el contexto seleccionado manualmente, **529**. Las cuatro respuestas fueron exactas en ambas condiciones. El ahorro observado fue del **88,0 %**. En la consulta sin material sobrante, la instrucción adicional consumió 12 tokens más.

El recuento cubrió la inferencia. La selección manual quedó fuera del recuento. El resultado depende del material y la tarea y no estima el ahorro de cuota en ChatGPT. La edición pública traslada la pauta como instrucciones portables.

## Créditos

Desarrollada para UTUK IA (Utukia) con asistencia de IA, bajo la dirección de Juan Manuel.

## Documentación de instalación

- [Habilidades en ChatGPT](https://help.openai.com/es-es/articles/20001066-skills-in-chatgpt)
- [Habilidades de repositorio en Codex](https://learn.chatgpt.com/docs/build-skills)
