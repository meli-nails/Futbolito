# Futbolito — reservas de canchas

Frontend de demostración construido con HTML, CSS y JavaScript vanilla.

## Ejecutar
Abrir `index.html` en un navegador. No requiere instalación, compilación ni servicios externos.

## Funciones frontend locales
- Portada responsive con selector de horarios y canchas.
- Fichas visuales para cuatro canchas de ejemplo.
- Formulario de reserva con cálculo del precio dividido por cantidad de jugadores.
- Un único responsable organiza la reserva y el pago al complejo; las transferencias entre compañeros quedan fuera de Futbolito.
- Opción para publicar partidos incompletos y mostrar lugares disponibles.
- Resumen de reserva compartible por WhatsApp.
- Panel visual del complejo con grilla de canchas, reservas de muestra, por cobrar e ingresos locales.
- Persistencia de demostración mediante localStorage en el navegador actual.

## Límites actuales
No hay backend, base de datos compartida, autenticación, pagos reales ni confirmación real de disponibilidad. Las cifras de seña, saldo y ocupación son datos ilustrativos de frontend. El panel y las reservas se guardan solamente en el navegador donde se ejecuta la página.

La integración con base de datos y Mercado Pago se realizará en una etapa posterior, después de aprobar el frontend.
