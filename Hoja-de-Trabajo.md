# Hoja de Trabajo

## Objetivos

* Posicionar a SportApp como un jugador principal en el segmento de las aplicaciones de salud y bienestar basadas en el deporte y la buena alimentación de sus usuarios en Latinoamerica.
* Incursionar en el segmento de las aplicaciones de apoyo y gestión a deportistas no profesionales
* Desarrollar una aplicación web y mobile que se diferencie de otras aplicaciones y plataformas ya existentes, ofreciendo servicios a
usuarios latinoamericanos para apoyar la práctica de la actividad física

## Restricciones de negocio

* SportApp tiene 8 semanas para diseñar la arquitectura de este sistema, incluidas pruebas de concepto y experimentos de arquitectura​
* SportApp  tiene 8 semanas para desarrollar una primera versión de la aplicación​
* Se tiene presupuesto para un equipo de arquitectura de 4 personas  y pagar un equipo de desarrollo de 4 personas​
* El recaudo de dinero proveniente de inversión de riesgo depende de mostrar un prototipo al finalizar las 16 semanas, por lo que esta fecha no es modificable

## Restricciones de tecnología

* Dado que el equipo de trabajo tiene experiencia en Python, esta tecnología debe ser utilizada como plataforma de ejecución de la nueva solución​
* Es mandatorio que se tengan clientes móviles y web para la solución​
* Uso de algún proveedor de nube para la solución


## Requisitos de calidad

* Se debe poder agendar una sesión con un entrenador/médico en menos de 2 segundos
* El registro, clasificación y recomendación de planes de un usuarios debe realizarse en menos de 3 segundos
* El registro de usuarios debe funcionar 7x24x365
* Cuando ocurren eventos masivos, como competencias o salidas deportivas, el registro de usuarios puede darse en grandes volúmenes, se debe seguir  respondiendo en el tiempo establecido, hasta con 1000 registros simultáneos
* La comunicación con aplicaciones complementarias (como strava) debe realizarse en menos de 2 segundos y se debe garantizar que ningún dato se pierda en caso de no contar con comunicación al momento de enviar la información a la aplicación tercera
* El cálculo y visualización de indicadores de salud como FTP y VO2 max debe ocurrir en menos de tres segundos después de terminado un evento deportivo



## Backlog de arquitectura
El Backlog de Arquitectura se manejó dentro del mismo [tablero del proyecto](https://github.com/users/monicabajonerodcastro/projects/2). 

Se definen los siguientes ítems relacionados a requisitos funcionales:

* [#1 - Crear Usuario](https://github.com/monicabajonerodcastro/SportApp/issues/1)
* [#2 - Ingreso de usuarios](https://github.com/monicabajonerodcastro/SportApp/issues/2)
* [#3 - Registro de Servicios](https://github.com/monicabajonerodcastro/SportApp/issues/3)
* [#4 - Vista de "Estado de Cuenta"](https://github.com/monicabajonerodcastro/SportApp/issues/4)
* [#5 - Recordatorios de ingesta de líquido y comida](https://github.com/monicabajonerodcastro/SportApp/issues/5)
* [#6 - Avisos sobre eventos cercanos](https://github.com/monicabajonerodcastro/SportApp/issues/6)
* [#7 - Gestión de Sesión de entrenamiento](https://github.com/monicabajonerodcastro/SportApp/issues/7)
* [#8 - Calendario de Entrenamientos](https://github.com/monicabajonerodcastro/SportApp/issues/8)

Se definen los siguientes ítems relacionados a atributos de calidad:

* [#26 - Latencia](https://github.com/monicabajonerodcastro/SportApp/issues/26)
* [#27 - Escalabilidad](https://github.com/monicabajonerodcastro/SportApp/issues/27)
* [#28 - Disponibilidad](https://github.com/monicabajonerodcastro/SportApp/issues/28)

Se definieron las siguientes historias necesarias para completar las tareas de Arquitecura bajo la [épica "Arquitectura"](https://github.com/monicabajonerodcastro/SportApp/milestone/5):
* [#9 - Creación EDT](https://github.com/monicabajonerodcastro/SportApp/issues/9)
* [#10 - Creación de objetivos de arquitectura](https://github.com/monicabajonerodcastro/SportApp/issues/10)
* [#11 - Creación de restricciones de negocio](https://github.com/monicabajonerodcastro/SportApp/issues/11)
* [#12 - Creación de restricciones de tecnología](https://github.com/monicabajonerodcastro/SportApp/issues/12)
* [#13 - Creación de requisitos de calidad](https://github.com/monicabajonerodcastro/SportApp/issues/13)
* [#14 - Definición de componentes a probar (Documento de estrategia de pruebas)](https://github.com/monicabajonerodcastro/SportApp/issues/14)
* [#15 - Definición de alcance de las pruebas (Documento de estrategia de pruebas)](https://github.com/monicabajonerodcastro/SportApp/issues/15)
* [#16 - Definición de tipos de pruebas (Documento de estrategia de pruebas)](https://github.com/monicabajonerodcastro/SportApp/issues/16)
* [#17 - Definición de problema de negocio a resolver (Visión de arquitectura)](https://github.com/monicabajonerodcastro/SportApp/issues/17)
* [#18 - Definición de objetivos de los stakeholders (Visión de Arquitectura)](https://github.com/monicabajonerodcastro/SportApp/issues/19)
* [#19 - Riesgos (Visión de Arquitectura)](https://github.com/monicabajonerodcastro/SportApp/issues/19)
* [#20 - Restricciones de negocio y tecnología (Visión de Arquitectura)](https://github.com/monicabajonerodcastro/SportApp/issues/20)
* [#21 - Esfuerzo estimado para construir la aplicación (Visión de Arquitectura)](https://github.com/monicabajonerodcastro/SportApp/issues/21)
* [#22 - Modelo de contexto (Visión de Arquitectura)](https://github.com/monicabajonerodcastro/SportApp/issues/22)
* [#23 - Modelo de dominio (Visión de Arquitectura)](https://github.com/monicabajonerodcastro/SportApp/issues/23)
* [#24 - Modelo de componentes (Visión de Arquitectura)](https://github.com/monicabajonerodcastro/SportApp/issues/24)
* [#25 - Modelo de despliegue (Visión de Arquitectura)](https://github.com/monicabajonerodcastro/SportApp/issues/25)
