## Escenarios de Calidad

### Escalabilidad
1. COMO usuario, CUANDO ejecute la opción de registrar usuario DADO QUE el modo de operación es carga máxima del sistema respecto a registro de usuarios registrando eventos masivos, QUIERO QUE los usuarios se registran en el sistema normalmente. Esto DEBE SUCEDER hasta 1.000 registros simultáneos.

2. COMO usuario, CUANDO ejecute la opción de usuario realiza y registra una actividad de entrenamiento/evento DADO QUE el modo de operación es carga máxima del sistema respecto monitoreo y notificación de usuarios durante eventos masivos, QUIERO QUE los usuarios sean monitoreados y notificados normalmente. Esto DEBE SUCEDER hasta 1,000 registros simultáneos.

### Disponibilidad
1. COMO usuario, CUANDO ejecute la opción de ingresar usuario DADO QUE el modo de operación es operación normal, QUIERO que el usuario sea ingresado al sistema. Esto DEBE SUCEDER 7x24x365.

2. COMO SportApp, CUANDO se envié una alerta de alimentación de plan nutricional al usuario DADO QUE el modo de operación es operación normal, QUIERO la alerta se envie correctamente al deportista. Esto DEBE SUCEDER el 99.99% de las veces.

### Latencia
1. **COMO** usuario, **CUANDO** ejecute la opción de agendar sesión con entrenador/médico **DADO QUE** el modo de operación es en operación normal, **QUIERO** que la sesión es agendada en el sistema. Esto **DEBE SUCEDER** en menos de 2 segundos.

2. **COMO** usuario, **CUANDO** ejecute la opción de opción de registro de plan de entrenamiento **DADO QUE** el modo de operación es en operación normal, **QUIERO QUE** el plan de entrenamiento queda registrado en el sistema. Esto **DEBE SUCEDER** en menos de 3 segundos.

### Confidencialidad
1. COMO usuario, CUANDO ejecute la opción de opción de solicitar información de usuario DADO QUE el modo de operación es operación normal, QUIERO que solo se muestre la información autorizada para el usuario. Esto DEBE SUCEDER 100% de las veces que se intente consultar información no autorizada.

2. COMO usuario entrenador, CUANDO ejecute la opción de opción de ver la historia clínica del deportista DADO QUE el modo de operación es operación normal, QUIERO que solo se muestre la información del deportista que tengo asignado. Esto DEBE SUCEDER 100% de las veces que se intente consultar la historia clínica del deportista.