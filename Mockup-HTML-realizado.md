### **index.html**

#### **Descripción**
Este archivo es la página principal del sitio web de "Consultores IyG". Contiene la estructura HTML y los elementos necesarios para mostrar la información de la empresa, incluyendo la navegación, servicios, formulario de contacto, información de "Nosotros" y el pie de página.

---

#### **Estructura del archivo**

1. **Encabezado (`<head>`)**
   - Contiene los metadatos del documento, como el título, enlaces a hojas de estilo y scripts externos.
   - **Recursos utilizados:**
     - Bootstrap 5 (CSS y JS) para diseño responsivo.
     - Bootstrap Icons para iconos.
     - Archivo CSS personalizado: `style.css`.
     - Favicon: `orig_480x480.png`.

2. **Cuerpo (`<body>`)**
   - Contiene las secciones principales del sitio web.

---

#### **Secciones principales**

1. **Navbar (Barra de navegación)**
   - Ubicación: Al inicio del `<body>`.
   - Descripción: Barra de navegación responsiva con enlaces a las secciones principales del sitio:
     - Inicio
     - Nuestros Servicios
     - Contáctanos
     - Nosotros
   - Utiliza clases de Bootstrap para el diseño y funcionalidad.

2. **Hero**
   - Ubicación: Después del navbar.
   - Descripción: Sección introductoria con un título y una breve descripción de la empresa.
   - Contenido:
     - Imagen destacada.
     - Texto que describe los servicios y el compromiso de la empresa.

3. **Nuestros Servicios**
   - Ubicación: Después de la sección Hero.
   - Descripción: Sección que muestra los servicios ofrecidos por la empresa.
   - Contenido:
     - Título: "Servicios".
     - Contenedor dinámico (`#servicios-container`) donde se cargan las tarjetas de servicios mediante JavaScript.

4. **Formulario de Contacto**
   - Ubicación: Después de la sección de servicios.
   - Descripción: Formulario para que los usuarios puedan enviar consultas o solicitudes.
   - Campos del formulario:
     - Nombre Completo
     - Email
     - Servicio (desplegable)
     - Región (desplegable)
     - Ciudad (desplegable)
     - Requerimientos (textarea)
   - Incluye validación de campos con mensajes de error.

5. **Información de Contacto**
   - Ubicación: Junto al formulario de contacto.
   - Descripción: Información adicional de contacto, como:
     - Dirección física.
     - Teléfono.
     - Dominio del sitio web.
     - Correo electrónico.
   - Incluye un mapa incrustado de Google Maps.

6. **Nosotros**
   - Ubicación: Después de la sección de contacto.
   - Descripción: Sección que muestra la misión y visión de la empresa.
   - Contenido:
     - Misión: Texto que describe el propósito de la empresa.
     - Visión: Texto que describe los objetivos a largo plazo.
     - Imágenes relacionadas con la misión y visión.

7. **Footer (Pie de página)**
   - Ubicación: Al final del `<body>`.
   - Descripción: Contiene información adicional y enlaces importantes.
   - Contenido:
     - Derechos reservados.
     - Desarrollado por Consultores IyG.
     - Enlaces a la política de privacidad y términos de servicio.
     - Iconos de redes sociales (Instagram y Facebook).

---

#### **Scripts utilizados**
1. **SweetAlert2**
   - Biblioteca para mostrar alertas personalizadas.
   - URL: `https://cdn.jsdelivr.net/npm/sweetalert2@11`.

2. **Scripts personalizados**
   - `componente_navbar_toggler.js`: Maneja la funcionalidad del navbar.
   - `componente_region_ciudad.js`: Carga las regiones y ciudades dinámicamente en el formulario.
   - `componente_card_servico.js`: Genera dinámicamente las tarjetas de servicios.
   - `componete_Nosotros.js`: Carga dinámicamente la misión y visión desde el backend.
   - `validar_formulario.js`: Valida los campos del formulario de contacto.

---

#### **Recursos adicionales**
- **CSS personalizado:** `style.css`
  - Define estilos específicos para el diseño del sitio.
- **Imágenes utilizadas:**
  - `imagen 2.png`, `imagen 3.png`, `imagen 4.png` (sección Nosotros y Hero).
  - `trans_800x800.PNG` (logo en el navbar).
  - `orig_480x480.png` (favicon).

---

#### **Ejemplo de estructura de una sección**
```html
<div id="contacto" class="d-flex justify-content-center align-items-center mt-5 ps-3">
    <h2 class="mt-5">Formulario de Contacto</h2>
</div>
<div class="container d-flex justify-content-center align-items-center mt-5">
    <div class="w-50">
        <form id="formularioContacto">
            <div class="mb-3">
                <label for="nombreForm" class="form-label">Nombre Completo</label>
                <input type="text" class="form-control border-primary" id="nombreForm" />
                <span class="text-danger error-message" id="error-nombre"></span>
            </div>
            <!-- Más campos aquí -->
            <button type="submit" class="btn btn-primary w-100">Enviar</button>
        </form>
    </div>
</div>
```

---
