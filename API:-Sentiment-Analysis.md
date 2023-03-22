# Descripción
Esta API es un servicio de análisis de sentimientos que recibe un texto en español y devuelve un valor numérico entre 1 y 5 que indica el tono emocional del texto. 
Los valores que devuelve tienen la siguiente referencia:

1: miedo

2: enfadado

3: triste

4: feliz

5: neutro

## Aspectos Técnicos

Para usar esta API, se debe enviar una solicitud POST al siguiente endpoint:

https://flask-production-782a.up.railway.app/sentiment

El cuerpo de la solicitud debe contener un objeto JSON con la clave “text” y el valor del texto a analizar. Por ejemplo:

Body = {‘text’:‘el texto que analizaremos’}

La respuesta de la API será otro objeto JSON con la clave “sentiment” y el valor del análisis de sentimientos. Por ejemplo:

{‘sentiment’: 5}