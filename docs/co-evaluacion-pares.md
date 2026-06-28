# Coevaluación entre pares

Completa este formato cuando revises el proyecto de un compañero o equipo.

## Datos generales

* **Nombre de quien revisa:** Juan David Rodríguez García
* **Nombre del compañero o equipo revisado:** Equipo de Desarrollo Web
* **Fecha:** 28 de junio de 2026
* **Proyecto revisado:** Sistema de Registro de Visitantes

## Revisión técnica

| Criterio                                              | Observación                                                             |
| ----------------------------------------------------- | ----------------------------------------------------------------------- |
| El proyecto ejecuta correctamente con `npm run start` | El proyecto inicia correctamente y carga sin inconvenientes.            |
| JSON Server funciona y muestra datos en `/visitantes` | Los registros se almacenan y consultan correctamente desde JSON Server. |
| El formulario valida datos obligatorios               | Las validaciones funcionan y muestran mensajes claros.                  |
| La tabla muestra registros correctamente              | Los datos registrados aparecen correctamente en la tabla.               |
| El sitio es claro para un usuario nuevo               | La interfaz es sencilla y fácil de entender.                            |
| La vista móvil es usable                              | El diseño responde adecuadamente en pantallas pequeñas.                 |
| La consola no muestra errores críticos                | No se observaron errores importantes durante las pruebas.               |
| El código está organizado                             | El proyecto mantiene una estructura clara entre HTML, CSS y JavaScript. |

## Fortalezas encontradas

Escribe mínimo dos aspectos positivos del proyecto:

1. El formulario cuenta con validaciones claras que evitan registros incorrectos.
2. La interfaz es organizada, intuitiva y facilita la navegación del usuario.

## Bugs o mejoras recomendadas

| ID sugerido | Observación                                                                   | Prioridad | Evidencia o pasos para reproducir                           |
| ----------- | ----------------------------------------------------------------------------- | --------- | ----------------------------------------------------------- |
| PAR-001     | Mejorar el contraste de algunos textos secundarios para facilitar la lectura. | Baja      | Revisar la sección de información en dispositivos móviles.  |
| PAR-002     | Agregar confirmación visual después de actualizar un registro.                | Media     | Editar un registro y verificar que el cambio fue realizado. |
| PAR-003     | Agregar validación para evitar espacios al inicio o final del nombre.         | Baja      | Escribir un nombre con espacios y registrar el formulario.  |

## Retroalimentación escrita

> El proyecto presenta una buena organización y cumple correctamente con las funciones principales. Las validaciones ayudan a mantener la integridad de los datos y la interfaz resulta fácil de utilizar. Como mejora, sería conveniente reforzar algunos aspectos de accesibilidad y agregar mensajes visuales adicionales para confirmar determinadas acciones del usuario.

## Compromiso de mejora del equipo revisado

Después de recibir la retroalimentación, escribe qué cambios decidiste aplicar:

1. Mejorar el contraste de algunos elementos visuales.
2. Agregar una confirmación al actualizar registros.
3. Optimizar la validación del campo nombre para eliminar espacios innecesarios.
