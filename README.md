# Implementación de Galerías y Catálogo en WordPress (Elementor)

## Descripción

Este proyecto consistió en la mejora de una página web existente en WordPress, donde el objetivo principal fue transformar elementos estáticos en una experiencia interactiva.

El cliente requería que cajas con imágenes (Icon Box / Flip Box) se convirtieran en accesos dinámicos a galerías visuales, mejorando la navegación y la experiencia del usuario.

---

## Objetivo

Implementar una experiencia interactiva donde:

* Las cajas abran galerías en popup
* Las imágenes se visualicen en lightbox
* El fondo se oscurezca correctamente
* Se integren múltiples galerías reutilizables
* Se agregue acceso a un catálogo en PDF

---

## Tecnologías utilizadas

* WordPress
* Elementor / Elementor Pro
* CSS personalizado

---

## Implementaciones realizadas

### 1. Creación de galerías en popup

Se implementaron galerías utilizando popups de Elementor:

* Creación de popups individuales
* Uso del widget de galería
* Carga de imágenes desde la biblioteca

**Configuración:**

* Sin títulos
* Sin descripciones
* Sin overlays de texto

---

### 2. Popup transparente + fondo oscurecido

**Problema:**
El overlay nativo de Elementor no funcionaba correctamente.

**Solución:**
Se implementó un overlay manual con CSS:

```css
selector::before {
  content: "";
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: -1;
}
```

**Resultado:**

* Popup transparente
* Fondo oscurecido correctamente
* Compatible con el tema

---

### 3. Apertura desde Icon Box / Flip Box

**Configuración:**

1. Seleccionar caja
2. Enlace → Etiquetas dinámicas
3. Elegir Popup
4. Acción: Abrir popup

---

### 4. Lightbox (visualización de imágenes)

**Configuración:**

* Activado en la galería
* Sin textos
* Cierre mediante:

  * Click fuera
  * Tecla ESC

---

### 5. Corrección de capas (z-index)

**Problema:**
La galería se superponía al lightbox.

**Solución:**

```css
.elementor-lightbox {
  z-index: 999999 !important;
}

.elementor-popup-modal {
  z-index: 999998 !important;
}
```

---

### 6. Botón de cierre

**Problemas detectados:**

* Aparecía antes que la galería
* Posicionamiento incorrecto
* Desaparecía con ciertos estilos

**Solución:**

```css
.dialog-close-button {
  position: fixed !important;
  top: 20px;
  right: 20px;
  z-index: 1000000;
}
```

---

### 7. Optimización de velocidad (fade-in)

**Ajustes:**

* Animación del popup: `0.2s – 0.3s`
* Eliminación de animaciones innecesarias

**Resultado:**

* Apertura rápida y fluida

---

### 8. Reutilización de galerías

**Método:**

1. Crear nuevo popup
2. Copiar contenedor base
3. Pegar en nuevo popup
4. Reemplazar imágenes

**Beneficios:**

* Consistencia visual
* Menor mantenimiento
* Escalabilidad

---

### 9. Control de tamaño de galerías

Configuración desde contenedor:

* Ancho: Caja
* `max-width` definido (ej: 1200px)

**Opcional CSS:**

```css
selector {
  max-width: 1200px;
  margin: 0 auto;
}
```

---

### 10. Integración de catálogo (PDF)

**Pasos:**

1. Subir PDF en medios
2. Copiar URL
3. Asignar enlace a la caja

**Configuración recomendada:**

* Abrir en nueva pestaña

---

## Resultado final

* Galerías en popup funcionales
* Lightbox correctamente implementado
* Fondo oscurecido profesional
* Navegación clara e intuitiva
* Sistema reutilizable
* Integración de catálogo en PDF

---

## Buenas prácticas aplicadas

* Mantener un popup base sin modificar
* Nombrar correctamente:

  * Galería – Evento
  * Galería – Producto
* Optimizar imágenes (peso y tamaño)
* Evitar múltiples animaciones simultáneas

---

## Autor

**Lucía Pintos**
Frontend Developer

Proyecto desarrollado en entorno WordPress, enfocado en mejorar la experiencia de usuario mediante interacciones dinámicas y reutilización de componentes.
