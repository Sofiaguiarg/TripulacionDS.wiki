# API: generación de imágenes
Esta API permite crear imágenes a partir de textos dados por el usuario. La API utiliza un modelo de inteligencia artificial que genera imágenes realistas y creativas basadas en el texto. Es fácil de usar y solo requiere enviar un parámetro llamado prompt con el texto deseado. 
La API devuelve dos imágenes en formato PNG.

## Detalles técnicos de la API

URL: https://flask-production-782a.up.railway.app/image  

Método: POST 

Parámetros: 

prompt: El texto que se quiere convertir en imagen. 

Respuesta: Una imagen generada a partir del texto del parámetro prompt. 


### Ejemplo: 
Promt: “Hola Mundo” 

Respuesta: 

## Posibles errores que puede arrojar:

Algunos errores que puede arrojar la API son:

400 Bad Request: Si el parámetro prompt está vacío o tiene un formato inválido.

404 Not Found: Si la URL de la API no existe o está mal escrita.

405 Method Not Allowed: Si se usa un método diferente a POST para acceder a la API.

500 Internal Server Error: Si hay algún problema con el servidor o la aplicación de Flask que impide generar la imagen.

Para manejar estos errores, se puede usar el decorador @app.errorhandler en Flask y devolver un mensaje personalizado o una página de error

https://flask.palletsprojects.com/en/2.0.x/errorhandling/

