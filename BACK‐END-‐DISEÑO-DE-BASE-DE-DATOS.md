# Documentación de la Base de Datos

Este documento describe la estructura de la base de datos utilizada en el proyecto.

## Tablas

### 1. `Nosotros`
Tabla que almacena información sobre la misión y visión de la empresa.

| Campo       | Tipo                | Restricciones                     |
|-------------|---------------------|------------------------------------|
| `id`        | BIGINT UNSIGNED     | PRIMARY KEY, AUTO_INCREMENT, NOT NULL |
| `Misionbigint` | VARCHAR(255)       | NOT NULL                          |
| `Vision`    | VARCHAR(255)        | NOT NULL                          |

---

### 2. `Servicios`
Tabla que almacena los servicios ofrecidos por la empresa.

| Campo       | Tipo                | Restricciones                     |
|-------------|---------------------|------------------------------------|
| `id`        | BIGINT UNSIGNED     | PRIMARY KEY, AUTO_INCREMENT, NOT NULL |
| `Nombre`    | VARCHAR(255)        | NOT NULL                          |
| `Costo`     | BIGINT              | NOT NULL                          |
| `Duracion`  | BIGINT              | NOT NULL                          |
| `Tipo`      | BIGINT              | NOT NULL                          |

---

### 3. `Ciudades`
Tabla que almacena las ciudades donde se ofrecen los servicios.

| Campo       | Tipo                | Restricciones                     |
|-------------|---------------------|------------------------------------|
| `id`        | BIGINT UNSIGNED     | PRIMARY KEY, AUTO_INCREMENT, NOT NULL |
| `nombre`    | VARCHAR(255)        | NOT NULL                          |

---

### 4. `ServiciosCiudades`
Tabla intermedia que relaciona los servicios con las ciudades donde están disponibles.

| Campo         | Tipo                | Restricciones                     |
|---------------|---------------------|------------------------------------|
| `id`          | BIGINT UNSIGNED     | PRIMARY KEY, AUTO_INCREMENT, NOT NULL |
| `idServicio`  | BIGINT UNSIGNED     | FOREIGN KEY, NOT NULL             |
| `idCiudad`    | BIGINT UNSIGNED     | FOREIGN KEY, NOT NULL             |

#### Relaciones:
- `idServicio` es una clave foránea que referencia el campo `id` de la tabla `Servicios`.
- `idCiudad` es una clave foránea que referencia el campo `id` de la tabla `Ciudades`.

---

## Relaciones entre Tablas

1. **`ServiciosCiudades` → `Servicios`**  
   Relación: Muchos a Uno  
   Descripción: Cada registro en `ServiciosCiudades` está asociado a un servicio en la tabla `Servicios`.

2. **`ServiciosCiudades` → `Ciudades`**  
   Relación: Muchos a Uno  
   Descripción: Cada registro en `ServiciosCiudades` está asociado a una ciudad en la tabla `Ciudades`.

---

## Notas
- Las tablas están diseñadas para garantizar la integridad referencial mediante claves foráneas.
- Antes de crear las tablas, se eliminan si ya existen para evitar conflictos.
![image](https://github.com/user-attachments/assets/453d63e5-8e1e-4515-bf47-59438fa603b0)
