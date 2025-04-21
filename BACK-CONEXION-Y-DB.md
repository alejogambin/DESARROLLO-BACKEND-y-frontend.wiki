### **DB.php**

#### **Descripción**
Este archivo contiene la clase `Database`, que se encarga de gestionar la conexión a la base de datos. Utiliza PDO para establecer una conexión segura y eficiente con la base de datos.

#### **Clase**
- **Database**
  - Clase estática que proporciona una única conexión a la base de datos.

#### **Métodos**
1. **conectar()**
   - Descripción: Establece una conexión con la base de datos utilizando PDO. Si la conexión ya existe, la reutiliza.
   - Funcionamiento:
     - Verifica si la conexión (`$connection`) es `null`.
     - Si es `null`, intenta crear una nueva conexión utilizando los parámetros de configuración (`host`, `dbname`, `username`, `password`).
     - Configura el charset a `utf8` y establece el modo de error de PDO a `PDO::ERRMODE_EXCEPTION` para manejar errores de manera adecuada.
     - Si ocurre un error durante la conexión, lanza una excepción con el mensaje de error.
   - Retorno: Devuelve la conexión PDO activa.

#### **Parámetros de conexión**
- **Host:** `localhost`
- **Nombre de la base de datos:** `consultoraig`
- **Usuario:** `root`
- **Contraseña:** (vacía por defecto)

#### **Ejemplo de uso**
```php
$db = Database::conectar();
```
![Captura de pantalla 2025-04-20 214254](https://github.com/user-attachments/assets/b7f1d77f-370f-4d39-85f5-bf28c2a0d9ab)

---

### **index.php**

#### **Descripción**
Este archivo actúa como el punto de entrada principal para la API. Gestiona las solicitudes HTTP y las redirige a los controladores correspondientes según la ruta (`api`) y el método HTTP (`GET`, `POST`, `PUT`, `DELETE`).

#### **Funcionamiento**
1. **CORS y configuración de cabeceras**
   - Habilita CORS para permitir solicitudes desde cualquier origen.
   - Establece el tipo de contenido de las respuestas como `application/json`.

2. **Rutas disponibles**
   - `serviciosciudades`: Gestiona las relaciones entre servicios y ciudades.
   - `servicios`: Gestiona las operaciones relacionadas con los servicios.
   - `nosotros`: Gestiona las operaciones relacionadas con la información de "Nosotros".
   - `ciudades`: Gestiona las operaciones relacionadas con las ciudades.

3. **Estructura del switch**
   - Según el valor de la variable `$_GET['api']`, carga el controlador correspondiente.
   - Verifica el método HTTP (`GET`, `POST`, `PUT`, `DELETE`) y llama al método adecuado del controlador.
   - Si el método no es permitido, devuelve un mensaje de error en formato JSON.
   - Si la ruta no coincide con ninguna de las disponibles, devuelve un mensaje de "Ruta no encontrada".

#### **Rutas y métodos**
1. **`serviciosciudades`**
   - Métodos soportados:
     - `GET`: Llama al método `listar()` del controlador `ServiciosCiudadesController`.
     - `POST`: Llama al método `crear()` del controlador `ServiciosCiudadesController`.
     - `PUT`: Llama al método `actualizar()` del controlador `ServiciosCiudadesController`.
     - `DELETE`: Llama al método `eliminar()` del controlador `ServiciosCiudadesController`.

2. **`servicios`**
   - Métodos soportados:
     - `GET`: Llama al método `listar()` del controlador `ServiciosController`.
     - `POST`: Llama al método `crear()` del controlador `ServiciosController`.
     - `PUT`: Llama al método `actualizar()` del controlador `ServiciosController`.
     - `DELETE`: Llama al método `eliminar()` del controlador `ServiciosController`.

3. **`nosotros`**
   - Métodos soportados:
     - `GET`: Llama al método `listar()` del controlador `NosotrosController`.
     - `POST`: Llama al método `crear()` del controlador `NosotrosController`.
     - `PUT`: Llama al método `actualizar()` del controlador `NosotrosController`.
     - `DELETE`: Llama al método `eliminar()` del controlador `NosotrosController`.

4. **`ciudades`**
   - Métodos soportados:
     - `GET`: Llama al método `listar()` del controlador `CiudadesController`.
     - `POST`: Llama al método `crear()` del controlador `CiudadesController`.
     - `PUT`: Llama al método `actualizar()` del controlador `CiudadesController`.
     - `DELETE`: Llama al método `eliminar()` del controlador `CiudadesController`.

5. **Ruta no encontrada**
   - Si la ruta no coincide con ninguna de las anteriores, devuelve:
     ```json
     { "message": "Ruta no encontrada." }
     ```

#### **Ejemplo de solicitud**
- **GET** `/index.php?api=ciudades`
  - Devuelve la lista de ciudades.
- **POST** `/index.php?api=servicios`
  - Crea un nuevo servicio (requiere datos en el cuerpo de la solicitud).

![Captura de pantalla 2025-04-20 214529](https://github.com/user-attachments/assets/14451f0f-df5d-4f9e-8c8c-93545960adc3)
![Captura de pantalla 2025-04-20 214608](https://github.com/user-attachments/assets/a27abb76-8455-4a55-8991-a1b04ddbbade)
![Captura de pantalla 2025-04-20 214631](https://github.com/user-attachments/assets/13191f4f-2563-4133-bc8f-2f70029daedd)


---
