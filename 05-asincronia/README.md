# Práctica 5 - Asincronía en JavaScript

## Descripción

Esta App web consta de tres secciones: un simulador de carga de recursos que compara peticiones secuenciales vs paralelas usando `async/await` y `Promise.all`, un temporizador regresivo con `setInterval` que nos incluye barra de progreso y alerta visual al llegar a 10 segundos, y un módulo de manejo de errores con `try/catch` que implementa reintentos automáticos con backoff exponencial.

---

## Código

### Función que retorna promesa con `setTimeout`

```javascript
function simularPeticion(nombre, tiempoMin = 500, tiempoMax = 2000, fallar = false) {
  return new Promise((resolve, reject) => {
    const tiempoDelay = Math.floor(Math.random() * (tiempoMax - tiempoMin + 1)) + tiempoMin;

    setTimeout(() => {
      if (fallar) {
        reject(new Error(`Error al cargar ${nombre}`));
      } else {
        resolve({
          nombre,
          tiempo: tiempoDelay,
          timestamp: new Date().toLocaleTimeString()
        });
      }
    }, tiempoDelay);
  });
}
```

### Carga secuencial con `await` consecutivos

```javascript
async function cargarSecuencial() {
  const inicio = performance.now();

  try {
    const usuario = await simularPeticion('Usuario', 500, 1000);
    mostrarLog(`✓ ${usuario.nombre} cargado en ${formatearTiempo(usuario.tiempo)}`, 'success');

    const posts = await simularPeticion('Posts', 700, 1500);
    mostrarLog(`✓ ${posts.nombre} cargados en ${formatearTiempo(posts.tiempo)}`, 'success');

    const comentarios = await simularPeticion('Comentarios', 600, 1200);
    mostrarLog(`✓ ${comentarios.nombre} cargados en ${formatearTiempo(comentarios.tiempo)}`, 'success');

    const total = performance.now() - inicio;
    tiempoSecuencial = total;
    mostrarLog(`✅ Secuencial completado en ${formatearTiempo(total)}`, 'success');
  } catch (error) {
    mostrarLog(`❌ Error: ${error.message}`, 'error');
  }
}
```

### Carga paralela con `Promise.all`

```javascript
async function cargarParalelo() {
  const inicio = performance.now();

  try {
    const promesas = [
      simularPeticion('Usuario', 500, 1000),
      simularPeticion('Posts', 700, 1500),
      simularPeticion('Comentarios', 600, 1200)
    ];

    const resultadosPromesas = await Promise.all(promesas);

    resultadosPromesas.forEach((resultado) => {
      mostrarLog(`✓ ${resultado.nombre} cargado en ${formatearTiempo(resultado.tiempo)}`, 'success');
    });

    const total = performance.now() - inicio;
    tiempoParalelo = total;
    mostrarLog(`✅ Paralelo completado en ${formatearTiempo(total)}`, 'success');
  } catch (error) {
    mostrarLog(`❌ Error: ${error.message}`, 'error');
  }
}
```

### Temporizador con `setInterval`

```javascript
function iniciar() {
  if (intervaloId) return;

  const tiempo = parseInt(inputTiempo.value);
  if (isNaN(tiempo) || tiempo <= 0) {
    alert('Ingresa un tiempo válido');
    return;
  }

  tiempoRestante = tiempo;
  tiempoInicial = tiempo;
  btnIniciar.disabled = true;
  btnDetener.disabled = false;
  inputTiempo.disabled = true;
  actualizarDisplay();

  intervaloId = setInterval(() => {
    tiempoRestante--;
    actualizarDisplay();

    if (tiempoRestante <= 0) {
      detener();
      display.classList.add('alerta');
      alert('⏰ ¡Tiempo terminado!');
    }
  }, 1000);
}
```

### Manejo de errores con `try/catch` y reintentos

```javascript
async function fetchConReintentos(nombre, intentos = 3) {
  for (let i = 0; i < intentos; i++) {
    try {
      mostrarLogError(`⏳ Intento ${i + 1}/${intentos}...`, 'info');
      const resultado = await simularPeticion(nombre, 500, 1000, Math.random() > 0.5);
      mostrarLogError(`✓ Éxito en intento ${i + 1}: ${nombre} cargado`, 'success');
      return resultado;
    } catch (error) {
      mostrarLogError(`❌ Intento ${i + 1} falló: ${error.message}`, 'error');

      if (i < intentos - 1) {
        const espera = Math.pow(2, i) * 500;
        mostrarLogError(`⏰ Esperando ${espera}ms antes del siguiente intento...`, 'warning');
        await new Promise(resolve => setTimeout(resolve, espera));
      }
    }
  }

  mostrarLogError(`💥 Todos los intentos fallaron para ${nombre}`, 'error');
  throw new Error(`No se pudo cargar ${nombre} después de ${intentos} intentos`);
}
```

---

## Imágenes

### Estructura del proyecto 
![Estructura del Proyecto](assets/01-estructura.png)

### 1. Comparativa secuencial vs paralelo
1.1 Carga secuencial
![Carga Secuencial](assets/01-secuencial.png)


1.2 Carga Paralela 
![Carga Paralela](assets/01-paralela.png)

1.3 Comparativa
![Comparativa](assets/01-comparativa.png)

### 2. Temporizador funcionando

![Temporizador](assets/02-temporizador.png)

### 3. Manejo de errores

![Error](assets/03-error.png)

![Error 2](assets/03-error-2.png)

### Consola Limpia

![Consola Limpia](assets/05-consola.png)
