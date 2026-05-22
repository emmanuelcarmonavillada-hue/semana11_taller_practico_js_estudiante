# Bitacora de depuracion

## Datos del estudiante

- Nombre: Estudiante
- Grupo: No aplica
- Fecha: 22/05/2026
- Trabajo individual o pareja: Individual
- Integrante 2, si aplica:

## Tabla de errores encontrados

| No. | Error encontrado | Tipo de error | Archivo y linea aproximada | Como lo detecte | Correccion aplicada | Prueba realizada | Estado final |
|---:|---|---|---|---|---|---|---|
| 1 | validacion de producto usa asignacion | logico | js/app.js cerca de validarRegistro | lectura de codigo y pruebas | cambiar "=" por "===" | validacion de producto vacio | corregido |
| 2 | uso de variable "errors" no definida | referencia | js/app.js cerca de validarRegistro | lectura de codigo | usar "errores.push" | validacion de cantidad | corregido |
| 3 | condicion de errores siempre verdadera | logico | js/app.js en registrarProduccion | lectura de codigo | cambiar ">= 0" por "> 0" | envio de formulario con datos invalidos | corregido |
| 4 | bucle de tabla recorre de mas | flujo | js/app.js en renderTabla | lectura de codigo y falla posible | cambiar "<=" por "<" | renderizado de tabla con registros | corregido |
| 5 | calculo de total de cantidad usa cadena | tipo | js/app.js en calcularResumen | lectura de codigo | inicializar "totalCantidad" en 0 y convertir a numero | prueba de resumen en tests | corregido |
| 6 | clasificacion de cantidad usa asignacion | logico | js/app.js en clasificarCantidad | lectura de codigo | cambiar "=" por "===" | prueba de clasificacion | corregido |
| 7 | llamada a funcion de renderizado incorrecta | sintaxis | js/app.js en limpiarTodo | lectura de codigo | cambiar "renderTable()" por "renderTabla()" | limpiar registros | corregido |
| 8 | evento de boton de ejemplo se ejecuta antes | evento | js/app.js en inicializarEventos | lectura de codigo | pasar referencia "cargarDatosEjemplo" sin parens | boton de ejemplo en interfaz | corregido |

## Reflexion tecnica

1. Cual fue el error mas dificil de identificar y por que?

Respuesta: el error mas dificil fue la condicion de errores porque parecia correcta y hacia que el formulario nunca avanzara

2. Que utilidad tuvo la consola del navegador?

Respuesta: la consola ayuda a ver cuando hay errores en el codigo y a entender que parte falla

3. Que aprendiste sobre el control de flujos en JavaScript?

Respuesta: aprendi que hay que usar bien if y switch para guiar el programa y evitar asignar valores por error

4. Que buenas practicas aplicarias en tu proximo proyecto?

Respuesta: escribir nombres claros, validar datos antes, probar cada cambio y no cambiar todo al mismo tiempo
