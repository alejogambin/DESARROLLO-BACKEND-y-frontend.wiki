# CiudadesControllers.php
Descripción
Este controlador gestiona las operaciones relacionadas con las ciudades. Permite listar, crear, actualizar y eliminar registros de ciudades en la base de datos.

### Métodos
1. listar()

   * Descripción: Obtiene todas las ciudades almacenadas en la base de datos.
   * Retorno: JSON con la lista de ciudades.
2. crear()

   * Descripción: Crea una nueva ciudad en la base de datos.
   * Parámetros esperados (JSON):
   * nombre (string): Nombre de la ciudad.
   * Retorno: JSON con un mensaje de éxito o error.
3. actualizar()

   * Descripción: Actualiza los datos de una ciudad existente.
   * Parámetros esperados (JSON):
   * id (int): ID de la ciudad.
   * nombre (string): Nuevo nombre de la ciudad.
   * Retorno: JSON con un mensaje de éxito.
4. eliminar()

   * Descripción: Elimina una ciudad de la base de datos.
   * Parámetros esperados (JSON):
   * id (int): ID de la ciudad.
   * Retorno: JSON con un mensaje de éxito o error.

![Captura de pantalla 2025-04-20 211542](https://github.com/user-attachments/assets/c9b8eb9f-c2b9-4ecc-94c0-16aec876c187)

# NosotrosControllers.php
Descripción
Este controlador gestiona las operaciones relacionadas con la información de "Nosotros" (Misión y Visión). Permite listar, crear, actualizar y eliminar registros.

### Métodos
1. listar()

   * Descripción: Obtiene la información de "Nosotros" almacenada en la base de datos.
   * Retorno: JSON con los datos de "Nosotros".
2. crear()

   * Descripción: Crea un nuevo registro de "Nosotros".
   * Parámetros esperados (JSON):
   * Mision (string): Misión de la empresa.
   * Vision (string): Visión de la empresa.
   * Retorno: JSON con un mensaje de éxito o error.
3. actualizar()

   * Descripción: Actualiza los datos de "Nosotros".
   * Parámetros esperados (JSON):
   * id (int): ID del registro.
   * Mision (string): Nueva misión.
   * Vision (string): Nueva visión.
   * Retorno: JSON con un mensaje de éxito.
4. eliminar()

   * Descripción: Elimina un registro de "Nosotros".
   * Parámetros esperados (JSON):
   * id (int): ID del registro.
   * Retorno: JSON con un mensaje de éxito o error.

![Captura de pantalla 2025-04-20 211657](https://github.com/user-attachments/assets/95c22796-2b78-44dd-ae77-4ff889b75667)

# ServiciosControllers.php
Descripción
Este controlador gestiona las operaciones relacionadas con los servicios. Permite listar, crear, actualizar y eliminar servicios.

###  Métodos
1. listar()

   * Descripción: Obtiene todos los servicios almacenados en la base de datos.
   * Retorno: JSON con la lista de servicios.
2. crear()

   * Descripción: Crea un nuevo servicio en la base de datos.
   * Parámetros esperados (JSON):
   * Nombre (string): Nombre del servicio.
   * Costo (float): Costo del servicio.
   * Duracion (int): Duración del servicio (en días, horas, etc.).
   * Tipo (string): Tipo de servicio.
   * Retorno: JSON con un mensaje de éxito o error.
3. actualizar()

   * Descripción: Actualiza los datos de un servicio existente.
   * Parámetros esperados (JSON):
   * id (int): ID del servicio.
   * Nombre (string): Nuevo nombre del servicio.
   * Costo (float): Nuevo costo del servicio.
   * Duracion (int): Nueva duración del servicio.
   * Tipo (string): Nuevo tipo de servicio.
   * Retorno: JSON con un mensaje de éxito.
4. eliminar()

   * Descripción: Elimina un servicio de la base de datos.
   * Parámetros esperados (JSON):
   * id (int): ID del servicio.
   * Retorno: JSON con un mensaje de éxito o error.

![Captura de pantalla 2025-04-20 211850](https://github.com/user-attachments/assets/9a5e99fb-88ff-4b88-b8c6-c32ab79346f3)


# ServiciosCiudadesControllers.php
Descripción
Este controlador gestiona las relaciones entre servicios y ciudades. Permite listar, crear, actualizar y eliminar estas relaciones.

### Métodos
1. listar()

   * Descripción: Obtiene todas las relaciones entre servicios y ciudades.
   * Retorno: JSON con la lista de relaciones.
2. crear()

   * Descripción: Crea una nueva relación entre un servicio y una ciudad.
   * Parámetros esperados (JSON):
   * idServicios (int): ID del servicio.
   * idciudades (int): ID de la ciudad.
   * Retorno: JSON con un mensaje de éxito o error.
3. actualizar()

   * Descripción: Actualiza una relación existente entre un servicio y una ciudad.
   * Parámetros esperados (JSON):
   * id (int): ID de la relación.
   * idServicios (int): Nuevo ID del servicio.
   * idciudades (int): Nuevo ID de la ciudad.
   * Retorno: JSON con un mensaje de éxito.
4. eliminar()

   * Descripción: Elimina una relación entre un servicio y una ciudad.
   * Parámetros esperados (JSON):
   * id (int): ID de la relación.
   * Retorno: JSON con un mensaje de éxito o error.

![Captura de pantalla 2025-04-20 211929](https://github.com/user-attachments/assets/311f5190-bd6d-4ec5-9206-e9f34b4003ac)
