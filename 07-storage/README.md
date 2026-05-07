# PRÁCTICA 7

**Emanuel Leon**

---

## Descripción

En esta práctica se desarrolló una aplicación enfocada en el almacenamiento local de información utilizando LocalStorage.  
La aplicación permite guardar tareas, mantener los datos incluso después de recargar la página y cambiar dinámicamente entre distintos temas visuales.

También se trabajó con exportación e importación de datos en formato JSON y validación de la persistencia desde las herramientas del navegador.

---

## Resultados y Evidencias

### 1. Lista con tareas registradas
![Lista](assets/01-lista.png)

**Descripción:**  
Se agregaron varias tareas desde el formulario y estas se muestran automáticamente dentro de la lista principal.

---

### 2. Persistencia de datos
![Persistencia](assets/02-reload.png)

**Descripción:**  
Después de recargar la página, las tareas continúan almacenadas gracias al uso de LocalStorage.

---

### 3. Eliminación de tareas
![Eliminar](assets/03-eliminar.png)

**Descripción:**  
Se eliminó un elemento de la lista y la interfaz actualizó los datos correctamente mostrando el cambio realizado.

---

### 4. Cambio de tema
![Tema claro](assets/04-tema.png)

**Descripción:**  
La aplicación inicia utilizando el tema claro como apariencia predeterminada.

![Tema oscuro](assets/04-tema2.png)

**Descripción:**  
Al cambiar al modo oscuro, toda la interfaz adapta sus colores dinámicamente según la preferencia seleccionada.

---

### 5. LocalStorage en DevTools
![LocalStorage](assets/05-devtools.png)

**Descripción:**  
En DevTools > Application > Local Storage se verificó que las tareas y la preferencia de tema quedan almacenadas dentro del navegador.

---

### 6. Exportación e importación de datos
![Importar JSON](assets/06-importar.png)

**Descripción:**  
Se comprobó el uso de `JSON.parse()` y `JSON.stringify()` para convertir y recuperar correctamente la información almacenada.

---

### 7. Código del sistema de almacenamiento
![Storage Service](assets/07-storage.png)

**Descripción:**  
El archivo `storage.js` contiene la lógica utilizada para guardar, obtener, actualizar y eliminar datos desde LocalStorage.