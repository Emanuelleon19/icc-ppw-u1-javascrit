# Práctica 3 - Eventos 

## Descripción

La App web tiene dos secciones: un formulario de contacto con validación en tiempo real mediante eventos `blur` e `input`, y un sistema de tareas con event delegation. El formulario valida todos los campos que tenemos, va limpiando errores mientras se escribe tambien, muestra los datos enviados y se puede enviar con el atajo `Ctrl+Enter`. La lista que tenemos de tareas nos permite agregar, completar y eliminar con un solo listener en el contenedor padre.

---

## Código

### Validación del formulario con `preventDefault()`

```javascript
formulario.addEventListener('submit', (e) => {
  e.preventDefault();

  const nombreValido = validarNombre();
  const emailValido = validarEmail();
  const asuntoValido = validarAsunto();
  const mensajeValido = validarMensaje();

  if (nombreValido && emailValido && asuntoValido && mensajeValido) {
    mostrarResultado();
    resetearFormulario();
    return;
  }

  if (!nombreValido) {
    inputNombre.focus();
    return;
  }
  if (!emailValido) {
    inputEmail.focus();
    return;
  }
  if (!asuntoValido) {
    selectAsunto.focus();
    return;
  }
  textMensaje.focus();
});
```

### Event delegation en la lista de tareas

```javascript
listaTareas.addEventListener('click', (e) => {
  const action = e.target.dataset.action;

  if (!action) return;

  const item = e.target.closest('li');
  if (!item || !item.dataset.id) return;

  const id = Number(item.dataset.id);

  if (action === 'eliminar') {
    tareas = tareas.filter((tarea) => tarea.id !== id);
    renderizarTareas();
    return;
  }

  if (action === 'toggle') {
    const tarea = tareas.find((itemTarea) => itemTarea.id === id);
    if (tarea) {
      tarea.completada = !tarea.completada;
      renderizarTareas();
    }
  }
});
```

### Atajo de teclado con Ctrl+Enter

```javascript
document.addEventListener('keydown', (e) => {
  if (e.ctrlKey && e.key === 'Enter') {
    e.preventDefault();
    formulario.requestSubmit();
  }
});
```

---

## Imágenes

### 1. Validación

![Validación](assets/01-validacion.png)

### 2. Formulario procesado

![Formulario enviado](assets/02-formulario-enviado.png)

### 3. Event delegation funcionando

![Delegación de eventos](assets/03-delegacion.png)

![Delegacion en funcionamiento](assets/04-delegacion-2.png)

### 4. Contador de Tareas Actualizado

![contador de tareas actualizado](assets/04-contador.png)

### 5. Tareas Completadas

![Tareas Completadas](assets/05-tareas-completadas.png)