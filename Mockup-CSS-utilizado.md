### **style.css**

#### **Descripción**
Este archivo contiene los estilos personalizados para el diseño del sitio web de "Consultores IyG". Utiliza reglas CSS y media queries para garantizar un diseño responsivo y atractivo en diferentes tamaños de pantalla.

---

#### **Estructura del archivo**

1. **Estilos generales**
   - Define estilos básicos para elementos como la barra de navegación, imágenes, y el pie de página.

2. **Media Queries**
   - Contiene reglas específicas para pantallas grandes (mínimo 992px de ancho) y pantallas pequeñas (máximo 992px de ancho).

3. **Efectos interactivos**
   - Incluye efectos como el aumento de tamaño de imágenes al pasar el mouse (`hover`).

---

#### **Estilos principales**

1. **Barra de navegación personalizada**
   - Clase: `.custom-navbar`
   - Descripción: Estilo para la barra de navegación.
   - Propiedades:
     - Fondo azul: `background-color: #2471ed;`
     - Espaciado interno: `padding: 5px 10px;`

2. **Recorte de imágenes**
   - Clase: `.forma-img`
   - Descripción: Recorta las imágenes en una forma poligonal personalizada.
   - Propiedades:
     - `clip-path: polygon(50% 0%, 83% 12%, 100% 43%, 94% 78%, 68% 100%, 32% 100%, 6% 78%, 0% 43%, 17% 12%);`

   - Clase: `.img-first`
     - Descripción: Recorta la primera imagen en forma trapezoidal.
     - Propiedades:
       - `clip-path: polygon(0% 0%, 75% 0%, 100% 50%, 75% 100%, 0% 100%);`

   - Clase: `.img-second`
     - Descripción: Recorta la segunda imagen en forma de rombo.
     - Propiedades:
       - `clip-path: polygon(25% 0%, 100% 0%, 100% 100%, 25% 100%, 0% 50%);`

3. **Pie de página personalizado**
   - Clase: `.custom-footer`
   - Descripción: Estilo para el pie de página.
   - Propiedades:
     - Fondo azul: `background-color: #2471ed;`
     - Espaciado interno: `padding: 10px 0;`

4. **Margen superior para imágenes**
   - Clase: `.img-custom`
   - Descripción: Agrega un margen superior a las imágenes.
   - Propiedades:
     - Margen superior: `margin-top: 20px;`

5. **Iconos responsivos**
   - Clase: `.icon-responsive`
   - Descripción: Ajusta el tamaño de los iconos.
   - Propiedades:
     - Tamaño de fuente: `font-size: 1.5rem;`

6. **Efecto hover en imágenes**
   - Clase: `.img-hover-effect`
   - Descripción: Aplica un efecto de agrandamiento al pasar el mouse sobre las imágenes.
   - Propiedades:
     - Transición suave: `transition: transform 0.3s ease;`
     - Aumento de tamaño: `transform: scale(1.1);`

---

#### **Media Queries**

1. **Pantallas grandes (mínimo 992px de ancho)**
   - Selector: `@media (min-width: 992px)`
   - Descripción: Estilos aplicados a pantallas grandes.
   - Reglas:
     - Clase: `.img-custom`
       - Incrementa el margen superior a `100px`.

2. **Pantallas pequeñas (máximo 992px de ancho)**
   - Selector: `@media (max-width: 992px)`
   - Descripción: Estilos aplicados a pantallas pequeñas.
   - Reglas:
     - Clase: `.img-first`, `.img-second`
       - Cambia el recorte de las imágenes a una forma diferente:
         - `clip-path: polygon(50% 0%, 100% 0, 100% 35%, 100% 70%, 100% 75%, 50% 100%, 0 75%, 0% 70%, 0% 35%, 0 0);`
     - Clase: `.custom-icon`
       - Centra los íconos horizontal y verticalmente:
         - `display: flex;`
         - `justify-content: center;`
         - `align-items: center;`
     - Clase: `.icon-responsive`
       - Incrementa el tamaño de los íconos a `2rem`.
     - Clase: `.nav-custom`
       - Agrega un borde inferior blanco:
         - `border-bottom: rgb(255, 255, 255) solid 1px;`

---

#### **Ejemplo de uso**
```html
<div class="img-hover-effect">
    <img src="example.jpg" alt="Ejemplo" class="img-first">
</div>
```

---