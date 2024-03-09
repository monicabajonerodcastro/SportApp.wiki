## **Proposito del experimento**
El propósito del experimento es que la cola de mensajería de alertas reciba las notificaciones del plan nutricional para enviarlas al dispositivo, al menos el 99.99% de las veces. En caso de que no se tenga comunicación con el dispositivo, estas alertas deben mantenerse almacenadas en la cola hasta que se recupere la conexión ya así no perder las alertas y por tanto, no incumplir con la medida de la respuesta del escenario de calidad.

## **Historia de arquitectura asociada** 
[AR-32](https://uniandes-npereze.atlassian.net/browse/AR-32): **COMO** SportApp, **CUANDO** se envié una alerta de alimentación de plan nutricional al usuario **DADO QUE** el modo de operación es operación normal, **QUIERO** la alerta se envie correctamente al deportista. Esto **DEBE SUCEDER **el 99.99% de las veces.

Documento análisis: 
[POC-Experimento1.pdf](https://github.com/monicabajonerodcastro/SportApp/files/14547764/POC-Experimento1.pdf)

