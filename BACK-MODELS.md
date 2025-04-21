### **Ciudades.php**

#### **Descripción**
Este modelo gestiona las operaciones relacionadas con la tabla `Ciudades` en la base de datos. Permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) sobre las ciudades.

#### **Métodos**
1. **__construct()**
   - Descripción: Constructor de la clase. Establece la conexión con la base de datos utilizando la clase `Database`.

2. **getCiudades()**
   - Descripción: Obtiene todas las ciudades almacenadas en la tabla `Ciudades`.
   - Retorno: Un array asociativo con los datos de las ciudades.

3. **crearCiudades($nombre)**
   - Descripción: Inserta una nueva ciudad en la tabla `Ciudades`.
   - Parámetros:
     - `$nombre` (string): Nombre de la ciudad.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

4. **eliminarCiudades($id)**
   - Descripción: Elimina una ciudad de la tabla `Ciudades` por su ID.
   - Parámetros:
     - `$id` (int): ID de la ciudad a eliminar.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

5. **actualizarCiudades($id, $nombre)**
   - Descripción: Actualiza el nombre de una ciudad en la tabla `Ciudades` por su ID.
   - Parámetros:
     - `$id` (int): ID de la ciudad a actualizar.
     - `$nombre` (string): Nuevo nombre de la ciudad.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

![Captura de pantalla 2025-04-20 213021](https://github.com/user-attachments/assets/a0ed9ad4-5c45-4454-93eb-9a7a1007580e)

---

### **Nosotros.php**

#### **Descripción**
Este modelo gestiona las operaciones relacionadas con la tabla `Nosotros` en la base de datos. Permite realizar operaciones CRUD sobre la información de "Nosotros" (Misión y Visión).

#### **Métodos**
1. **__construct()**
   - Descripción: Constructor de la clase. Establece la conexión con la base de datos utilizando la clase `Database`.

2. **getNosotros()**
   - Descripción: Obtiene la información de "Nosotros" almacenada en la tabla.
   - Retorno: Un array asociativo con los datos de "Nosotros".

3. **crearNosotros($mision, $vision)**
   - Descripción: Inserta un nuevo registro en la tabla `Nosotros`.
   - Parámetros:
     - `$mision` (string): Misión de la empresa.
     - `$vision` (string): Visión de la empresa.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

4. **actualizarNosotros($id, $mision, $vision)**
   - Descripción: Actualiza un registro de "Nosotros" en la tabla por su ID.
   - Parámetros:
     - `$id` (int): ID del registro a actualizar.
     - `$mision` (string): Nueva misión.
     - `$vision` (string): Nueva visión.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

5. **eliminarNosotros($id)**
   - Descripción: Elimina un registro de "Nosotros" de la tabla por su ID.
   - Parámetros:
     - `$id` (int): ID del registro a eliminar.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

![Captura de pantalla 2025-04-20 213200](https://github.com/user-attachments/assets/5a3aac54-c8e9-450f-b3fd-d2f0d7805437)

---

### **ServiciosCiudades.php**

#### **Descripción**
Este modelo gestiona las operaciones relacionadas con la tabla `ServiciosCiudades` en la base de datos. Permite realizar operaciones CRUD sobre las relaciones entre servicios y ciudades.

#### **Métodos**
1. **__construct()**
   - Descripción: Constructor de la clase. Establece la conexión con la base de datos utilizando la clase `Database`.

2. **getServiciosCiudades()**
   - Descripción: Obtiene todas las relaciones entre servicios y ciudades almacenadas en la tabla.
   - Retorno: Un array asociativo con los datos de las relaciones.

3. **crearServicioCiudades($idServicios, $idCiudades)**
   - Descripción: Inserta una nueva relación entre un servicio y una ciudad en la tabla.
   - Parámetros:
     - `$idServicios` (int): ID del servicio.
     - `$idCiudades` (int): ID de la ciudad.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

4. **actualizarServicioCiudades($id, $idServicios, $idCiudades)**
   - Descripción: Actualiza una relación entre un servicio y una ciudad en la tabla por su ID.
   - Parámetros:
     - `$id` (int): ID de la relación a actualizar.
     - `$idServicios` (int): Nuevo ID del servicio.
     - `$idCiudades` (int): Nuevo ID de la ciudad.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

5. **eliminarServicioCiudades($id)**
   - Descripción: Elimina una relación entre un servicio y una ciudad de la tabla por su ID.
   - Parámetros:
     - `$id` (int): ID de la relación a eliminar.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

![Captura de pantalla 2025-04-20 213331](https://github.com/user-attachments/assets/8bc3126f-1b74-4a97-b585-f222dedc135c)

---

### **Servicios.php**

#### **Descripción**
Este modelo gestiona las operaciones relacionadas con la tabla `Servicios` en la base de datos. Permite realizar operaciones CRUD sobre los servicios.

#### **Métodos**
1. **__construct()**
   - Descripción: Constructor de la clase. Establece la conexión con la base de datos utilizando la clase `Database`.

2. **getServicios()**
   - Descripción: Obtiene todos los servicios almacenados en la tabla `Servicios`.
   - Retorno: Un array asociativo con los datos de los servicios.

3. **crearServicio($nombre, $costo, $duracion, $tipo)**
   - Descripción: Inserta un nuevo servicio en la tabla `Servicios`.
   - Parámetros:
     - `$nombre` (string): Nombre del servicio.
     - `$costo` (float): Costo del servicio.
     - `$duracion` (int): Duración del servicio.
     - `$tipo` (string): Tipo de servicio.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

4. **actualizarServicio($id, $nombre, $costo, $duracion, $tipo)**
   - Descripción: Actualiza un servicio en la tabla por su ID.
   - Parámetros:
     - `$id` (int): ID del servicio a actualizar.
     - `$nombre` (string): Nuevo nombre del servicio.
     - `$costo` (float): Nuevo costo del servicio.
     - `$duracion` (int): Nueva duración del servicio.
     - `$tipo` (string): Nuevo tipo de servicio.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

5. **eliminarServicio($id)**
   - Descripción: Elimina un servicio de la tabla por su ID.
   - Parámetros:
     - `$id` (int): ID del servicio a eliminar.
   - Retorno: `true` si la operación fue exitosa, `false` en caso contrario.

![Captura de pantalla 2025-04-20 213423](https://github.com/user-attachments/assets/c848488d-f46c-4870-b94b-8c61ffe2d38f)

---
