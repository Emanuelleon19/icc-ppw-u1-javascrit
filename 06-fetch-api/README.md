# PRÁCTICA 6

**Emanuel Leon**

---

## Descripción

En esta práctica se desarrolló una aplicación web capaz de consumir datos desde una API externa utilizando Fetch API.  
El proyecto permite realizar operaciones básicas tipo CRUD mediante JavaScript, mostrando información dinámica en la interfaz.

También se trabajó con manejo de estados de carga, validación visual de peticiones HTTP y simulación de errores usando JSONPlaceholder.

---

## Resultados y Evidencias

### 1. Datos cargados desde la API
![Lista](assets/01-lista.png)

**Descripción:**  
La aplicación realiza una petición GET a la API y renderiza los posts obtenidos en pantalla de forma dinámica.

---

### 2. Spinner de carga
![Spinner](assets/02-spinner.png)

**Descripción:**  
Mientras los datos son obtenidos desde la API se muestra un indicador visual de carga para informar al usuario que la petición sigue en proceso.

---

### 3. Creación de un nuevo post
![Crear](assets/03-crear.png)

**Descripción:**  
Se completó el formulario y al enviar los datos se añadió un nuevo elemento a la lista utilizando una petición POST.

---

### 4. Actualización de un post
![Editar](assets/04-editar.png)

**Descripción:**  
Se modificó la información de un post existente mediante una petición PUT. Los cambios se reflejan visualmente en la interfaz.

---

### 5. Eliminación de un elemento
![Eliminar](assets/05-eliminar.png)

**Descripción:**  
Después de ejecutar 2 peticiones DELETE, los elementos seleccionados desaparecen de la lista y el contador se actualiza correctamente.

---

### 6. Manejo de errores
![Error](assets/06-error.png)

**Descripción:**  
Se simuló un error modificando la URL de la API para comprobar el manejo de errores y la visualización de mensajes al usuario.

---

### 7. DevTools Network
![Network](assets/07-network.png)

**Descripción:**  
En la pestaña Network de las herramientas de desarrollo se observan las peticiones GET, POST, PUT y DELETE realizadas por la aplicación.

---

### 8. Código del servicio API y componentes
![API Service](assets/08-api-service.png)

**Descripción:**  
El archivo `apiService.js` contiene la lógica encargada de realizar las peticiones HTTP hacia la API externa.

![Components](assets/08-components.png)

**Descripción:**  
En `components.js` se implementaron los componentes visuales utilizados para renderizar los posts y mostrar el spinner de carga.