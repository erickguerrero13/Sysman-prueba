
# Colección Postman - JSONPlaceholder

Esta colección contiene dos peticiones de prueba utilizando la API pública JSONPlaceholder.

## Endpoints

### 1. GET - Obtener lista de posts
- **Método:** GET  
- **URL:** https://jsonplaceholder.typicode.com/posts  
- **Descripción:** Retorna una lista de publicaciones simuladas.

### 2. POST - Crear nuevo post
- **Método:** POST  
- **URL:** https://jsonplaceholder.typicode.com/posts  
- **Headers:**
  - Content-Type: application/json

- **Body (raw - JSON):**
```json
{
    "title": "foo",
    "body": "bar",
    "userId": 1
}
```

## Ejecución
1. Importar el archivo `API_Test_Collection_JSONPlaceholder.json` en Postman.
2. Ejecutar la petición GET para obtener datos simulados.
3. Ejecutar la petición POST para crear un nuevo registro.
