# PRÁCTICA 8

**Emanuel Leon**

---

## Descripción

En esta práctica se desarrolló un formulario de registro con validaciones personalizadas utilizando JavaScript, HTML y CSS.

La aplicación verifica distintos tipos de datos ingresados por el usuario, mostrando mensajes visuales de error y validación en tiempo real. También se implementó un indicador de fuerza de contraseña y control del estado del botón de envío.

---

## Resultados y Evidencias

### 1. Formulario vacío
![Formulario vacío](assets/01-formulario.png)

**Descripción:**  
Vista inicial del formulario antes de ingresar información. El botón de registro permanece deshabilitado.

---

### 2. Errores de validación
![Errores](assets/02-errores.png)

**Descripción:**  
Se ingresaron datos inválidos para comprobar las validaciones. Los campos muestran bordes rojos y mensajes de error específicos.

---

### 3. Campos válidos
![Campos válidos](assets/03-valido.png)

**Descripción:**  
Después de ingresar datos correctos, los campos cambian a color verde indicando que las validaciones fueron superadas.

---

### 4. Indicador de fuerza de contraseña
![Contraseña débil](assets/04-contrasena1.png)

**Descripción:**  
La contraseña ingresada tiene pocos caracteres y el indicador muestra un nivel bajo de seguridad.

![Contraseña media](assets/04-contrasena2.png)

**Descripción:**  
Se agregan más caracteres y el sistema detecta una seguridad intermedia.

![Contraseña fuerte](assets/04-contrasena3.png)

**Descripción:**  
La contraseña cumple con los requisitos definidos y el indicador muestra un nivel de seguridad alto.

---

### 5. Confirmación de contraseña
![Confirmación incorrecta](assets/05-confirmar.png)

**Descripción:**  
El sistema detecta que las contraseñas no coinciden y muestra un mensaje de advertencia junto al campo.

---

### 6. Envío exitoso
![Mensaje exitoso](assets/06-mensaje.png)

**Descripción:**  
Al completar correctamente el formulario, se habilita el botón de registro y se muestra un mensaje de confirmación.

---

### 7. Botón deshabilitado hasta validar
![Botón deshabilitado](assets/07-desactivado.png)

**Descripción:**  
El botón de envío permanece bloqueado mientras existan campos inválidos o incompletos dentro del formulario.

---

### 8. Código de validaciones
![Código validación 1](assets/08-codigo1.png)

**Descripción:**  
En `validacion.js` se implementaron las funciones encargadas de validar los campos requeridos y controlar los mensajes de error.

![Código validación 2](assets/08-codigo2.png)

**Descripción:**  
Se muestran funciones relacionadas con la validación completa del formulario, cálculo de mayoría de edad y evaluación de fuerza de contraseña.