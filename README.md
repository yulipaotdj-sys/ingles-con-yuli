# Inglés con Yuli

![Logo de Inglés con Yuli](icon-192.png)

Aplicación web instalable (PWA) para aprender inglés con lecciones y conversación con IA, pensada para personas que ya saben algo de inglés y quieren llegar a un nivel funcional en 6 a 12 meses. Incluye temas de programación.

## Qué hace

- **Examen de nivel:** 20 preguntas (A2 a C1) que estiman tu nivel entre A1 y C1.
- **Lecciones:** la IA crea una lección a tu nivel, con explicación en español, vocabulario, ejemplos con audio y una práctica corta. Los temas alternan inglés cotidiano y de programación (Java, Git, code review, APIs).
- **Conversación:** chat con "Yuli", que responde en inglés y corrige tus errores con una explicación breve en español.
- **Modo voz:** conversación manos libres. Yuli habla, tú respondes por el micrófono y ella contesta.
- **Plan de 6 meses o 1 año** y seguimiento de lecciones completadas.
- **Instalable en el celular** y con ícono propio. La interfaz funciona sin internet, pero las lecciones y la conversación sí lo necesitan.

## Cómo funciona

No hay servidor. Todo corre en tu navegador:

- La interfaz es HTML, CSS y JavaScript sin dependencias ni paso de compilación.
- La IA es la API de Gemini de Google, a la que la app llama directamente desde tu celular con tu propia clave gratuita.
- La voz usa el reconocimiento y la síntesis de voz del navegador (Web Speech API).
- Tu avance y tu clave se guardan en el almacenamiento local de tu navegador (`localStorage`).


## Estado

Proyecto personal en desarrollo. No está afiliado a Google ni a ningún servicio de aprendizaje de idiomas.
