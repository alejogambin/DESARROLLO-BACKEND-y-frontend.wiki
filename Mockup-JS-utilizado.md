### **validar_formulario.js**

#### **Descripción**
Este script valida los campos del formulario de contacto en tiempo real y muestra mensajes de error si los datos ingresados no cumplen con los requisitos. También incluye una función para limpiar el formulario después de un envío exitoso.

#### **Funciones principales**
1. **limpiarFormulario()**
   - Descripción: Limpia todos los campos del formulario y los mensajes de error.
   - Uso: Se llama después de un envío exitoso.

2. **limpiarErrores()**
   - Descripción: Limpia los mensajes de error previos en el formulario.
   - Uso: Se llama antes de validar los campos.

3. **validarFormulario(event)**
   - Descripción: Valida los campos del formulario y muestra mensajes de error si hay datos incorrectos o faltantes.
   - Validaciones:
     - Nombre: No puede estar vacío.
     - Email: Debe ser un correo válido.
     - Región: Debe seleccionarse una opción válida.
     - Ciudad: Debe seleccionarse una opción válida.
     - Requerimientos: No puede estar vacío.
   - Uso: Se ejecuta al enviar el formulario.

#### **Eventos**
- **submit**: Se agrega un evento al formulario para ejecutar la validación al intentar enviarlo.

---

### **componente_navbar_toggler.js**

#### **Descripción**
Este script gestiona el comportamiento del navbar en dispositivos móviles. Cierra automáticamente el menú desplegable si el usuario hace clic fuera del navbar.

#### **Funcionamiento**
1. Detecta clics en cualquier parte del documento.
2. Verifica si el navbar está abierto y si el clic ocurrió fuera del área del navbar.
3. Si ambas condiciones se cumplen, simula un clic en el botón del navbar para cerrarlo.

---

### **componete_Nosotros.js**

#### **Descripción**
Este script carga dinámicamente la misión y visión de la empresa desde un archivo JSON y las muestra en los elementos correspondientes del DOM.

#### **Funciones principales**
1. **cargarMision()**
   - Descripción: Realiza una solicitud HTTP para obtener la misión desde el archivo JSON y la muestra en el elemento correspondiente.

2. **cargarVision()**
   - Descripción: Realiza una solicitud HTTP para obtener la visión desde el archivo JSON y la muestra en el elemento correspondiente.

#### **Eventos**
- **DOMContentLoaded**: Llama a las funciones `cargarMision` y `cargarVision` al cargar la página.

---

### **componente_card_servico.js**

#### **Descripción**
Este script carga dinámicamente las tarjetas de servicios desde un archivo JSON y las muestra en un contenedor del DOM.

#### **Funciones principales**
1. **cargarServicios()**
   - Descripción: Realiza una solicitud HTTP para obtener los datos de los servicios desde un archivo JSON y genera tarjetas HTML para cada servicio.

#### **Eventos**
- **DOMContentLoaded**: Llama a la función `cargarServicios` al cargar la página.

---

### **script.js**

#### **Descripción**
Este script gestiona el comportamiento del navbar en dispositivos móviles. Es similar a componente_navbar_toggler.js y cierra automáticamente el menú desplegable si el usuario hace clic fuera del navbar.

---

### **componente_region_ciudad.js**

#### **Descripción**
Este script carga dinámicamente las regiones y ciudades desde un archivo JSON y las muestra en los elementos `<select>` del formulario.

#### **Funciones principales**
1. **cargarRegiones()**
   - Descripción: Realiza una solicitud HTTP para obtener las regiones desde un archivo JSON y las muestra en el elemento `<select>` correspondiente.

2. **cargarComunas(data, regionSeleccionada)**
   - Descripción: Carga las comunas correspondientes a la región seleccionada y las muestra en el elemento `<select>` de ciudades.

#### **Eventos**
- **DOMContentLoaded**: Llama a la función `cargarRegiones` al cargar la página.
- **change**: Detecta cambios en el `<select>` de regiones y carga las comunas correspondientes.

---