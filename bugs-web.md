# Reporte de QA Manual — Sauce Demo (`problem_user`)

**Evaluador:** Dario Gimenez  
**Fecha:** Noviembre 2026  
**Entorno probado:** Sauce Demo (`saucedemo.com`) — Usuario: `problem_user`

---

## BUG-01: Fallo al agregar o remover productos y textos tipo código visibles
- **Severidad:** Alta
- **Dónde ocurre:** Catálogo de productos (`inventory.html`).
- **Pasos para reproducirlo:**
  1. Iniciar sesión en Sauce Demo con el usuario `problem_user`.
  2. Intentar agregar al carrito productos como *Test.allTheThings() T-Shirt (Red)* o remover artículos ya agregados como *Sauce Labs Backpack*.
  3. Revisar los títulos, descripciones e imágenes de los productos en la lista.
- **Resultado esperado:** Todos los botones **Add to cart** y **Remove** deben responder correctamente, cada artículo debe mostrar su foto real y los textos deben ser descripciones comerciales limpias.
- **Resultado real:** 
  - El botón **Remove** en *Sauce Labs Backpack* no permite quitar el artículo y **Add to cart** en *Test.allTheThings() T-Shirt (Red)* no responde.
  - Se visualizan nombres con formato de función/código (`carry.allTheThings()` y `Test.allTheThings()`) y todos los productos muestran la misma imagen de un perro.
- **Evidencia:**

<img width="547" height="287" alt="bug1" src="https://github.com/user-attachments/assets/19b86fbb-f376-43a7-ab7e-b52c3d1bfaf1" />

<img width="582" height="270" alt="bug2" src="https://github.com/user-attachments/assets/4efd3813-6ddd-402b-b809-4ffe7090ba63" />

<img width="553" height="271" alt="bug3" src="https://github.com/user-attachments/assets/ad72daab-1d18-4f5c-a1f6-b77cfed5a445" />

- **Sugerencia:** Corregir los eventos de clic de los botones del inventario, asignar las rutas de imagen correspondientes a cada ID de producto y limpiar los textos antes de mostrarlos en pantalla.

---

## BUG-02: Sobrescritura de datos en el formulario de Checkout
- **Severidad:** Crítica
- **Dónde ocurre:** Formulario de información del comprador (`checkout-step-one.html`).
- **Pasos para reproducirlo:**
  1. Ingresar al carrito y hacer clic en **Checkout**.
  2. Escribir un nombre completo (por ejemplo, `JUAN`) en el campo **First Name**.
  3. Hacer clic en el campo **Last Name** para continuar completando el formulario.
- **Resultado esperado:** El texto ingresado en **First Name** debe mantenerse intacto y permitir escribir el apellido en **Last Name**.
- **Resultado real:** Al intentar escribir en **Last Name**, el texto del campo **First Name** se sobrescribe y queda reducido a una sola letra (`a`).
- **Evidencia:**

<img width="539" height="208" alt="bug4" src="https://github.com/user-attachments/assets/a8f40962-3d0f-4fbe-bb9f-083fa23b8718" />

<img width="548" height="231" alt="bug5" src="https://github.com/user-attachments/assets/40592db3-caef-480d-94ea-628aaa30a8e8" />

- **Sugerencia:** Revisar el enlace de estado (*state binding*) de los inputs del formulario para que cada campo guarde su valor de forma independiente.
