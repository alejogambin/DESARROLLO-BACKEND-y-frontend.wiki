### Documentación: CiudadesController
### El controlador CiudadesController es responsable de gestionar las operaciones relacionadas con las ciudades. Este archivo es parte de la arquitectura MVC (Modelo-Vista-Controlador) y utiliza el modelo Ciudades para interactuar con la base de datos.

### Descripción General
### Archivo: [CiudadesControllers.php](vscode-file://vscode-app/c:/Users/frede/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
### Ubicación: base_datos/controllers/
### Propósito: Proveer un método para listar las ciudades disponibles en la base de datos y devolverlas en formato JSON.
### Dependencias
### Este controlador depende del archivo models/Ciudades.php, que contiene la definición del modelo Ciudades. El modelo debe implementar el método getCiudades() para obtener los datos de las ciudades.

### Métodos
### listar()
### Descripción: Este método obtiene una lista de ciudades desde el modelo Ciudades y las devuelve en formato JSON.
### Funcionamiento:
### Crea una instancia del modelo Ciudades.
### Llama al método getCiudades() del modelo para obtener los datos.
### Convierte los datos obtenidos a formato JSON utilizando json_encode.
### Imprime el resultado en formato JSON.
### Uso: Este método es ideal para ser utilizado en APIs o peticiones AJAX.
### Retorno: Devuelve un JSON con la lista de ciudades.
### Ejemplo de Uso
### A continuación, se muestra un ejemplo de cómo utilizar el controlador CiudadesController:

![Captura de pantalla 2025-04-20 124358](https://github.com/user-attachments/assets/29539fd5-ddd3-4736-95dd-7f5173b4b971)

### Requisitos
### Modelo Ciudades: El archivo models/Ciudades.php debe existir y contener la clase Ciudades con el método getCiudades() implementado.
### Formato de Retorno: El método getCiudades() debe devolver un array con los datos de las ciudades.
### Notas
### Este controlador está diseñado para ser simple y directo, ideal para aplicaciones que necesitan exponer datos de ciudades en formato JSON.
### Se recomienda implementar manejo de errores en el método listar() para casos como:
### El modelo no devuelve datos.
### Ocurre un error en la base de datos.
### Este archivo puede ser extendido para incluir más métodos relacionados con las ciudades, como agregar, editar o eliminar ciudades.

![Captura de pantalla 2025-04-20 125616](https://github.com/user-attachments/assets/c6ed23f2-084b-4f15-b783-e0e58fe9b7ec)


### Documentación: NosotrosController
### El controlador NosotrosController es responsable de gestionar las operaciones relacionadas con la sección "Nosotros". Este archivo es parte de la arquitectura MVC (Modelo-Vista-Controlador) y utiliza el modelo Nosotros para interactuar con la base de datos.

### Descripción General
### Archivo: [NosotrosControllers.php](vscode-file://vscode-app/c:/Users/frede/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html)
### Ubicación: base_datos/controllers/
### Propósito: Proveer métodos para listar, crear, actualizar y eliminar información de la sección "Nosotros".
### Dependencias
### Este controlador depende del archivo models/Nosotros.php, que contiene la definición del modelo Nosotros. El modelo debe implementar los métodos necesarios para realizar las operaciones CRUD (Crear, Leer, Actualizar, Eliminar).

### Métodos
### listar()
### Descripción: Obtiene la información de la sección "Nosotros" desde el modelo y la devuelve en formato JSON.
### Funcionamiento:
### Crea una instancia del modelo Nosotros.
### Llama al método getNosotros() del modelo para obtener los datos.
### Convierte los datos obtenidos a formato JSON utilizando json_encode.
### Imprime el resultado en formato JSON.
### Retorno: Devuelve un JSON con la información de la sección "Nosotros".
### crear()
### Descripción: Permite crear un nuevo registro en la sección "Nosotros".
### Funcionamiento:
### Obtiene los datos enviados en el cuerpo de la solicitud (en formato JSON).
### Verifica que los campos Mision y Vision estén presentes.
### Llama al método crearNosotros() del modelo para insertar los datos en la base de datos.
### Devuelve un mensaje en formato JSON indicando el resultado de la operación.
### Parámetros esperados:
### Mision: La misión de la organización.
### Vision: La visión de la organización.
### Retorno: Devuelve un mensaje en JSON indicando si la operación fue exitosa o si hubo un error.
### actualizar()
### Descripción: Permite actualizar un registro existente en la sección "Nosotros".
### Funcionamiento:
### Obtiene los datos enviados en el cuerpo de la solicitud (en formato JSON).
### Llama al método actualizarNosotros() del modelo para actualizar los datos en la base de datos.
### Devuelve un mensaje en formato JSON indicando el resultado de la operación.
### Parámetros esperados:
### id: El identificador del registro a actualizar.
### Mision: La nueva misión.
### Vision: La nueva visión.
### Retorno: Devuelve un mensaje en JSON indicando si la operación fue exitosa.
### eliminar()
### Descripción: Permite eliminar un registro de la sección "Nosotros".
### Funcionamiento:
### Obtiene el identificador del registro a eliminar desde el cuerpo de la solicitud (en formato JSON).
### Llama al método eliminarNosotros() del modelo para eliminar el registro de la base de datos.
### Devuelve un mensaje en formato JSON indicando el resultado de la operación.
### Parámetros esperados:
### id: El identificador del registro a eliminar.
### Retorno: Devuelve un mensaje en JSON indicando si la operación fue exitosa.
### Ejemplo de Uso
### A continuación, se muestra un ejemplo de cómo utilizar el controlador NosotrosController:
