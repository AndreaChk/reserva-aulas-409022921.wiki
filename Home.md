# DIAGRAMAS UML

## Diagrama de Casos de Uso

![Diagrama de Casos de Uso](https://raw.githubusercontent.com/AndreaChk/reserva-aulas-409022921/main/img/DiagramaCasoDeUsoBooKlass.png)

Este diagrama representa las interacciones principales entre el alumno, el administrador y el sistema. 
Este identifica las funcionalidades que tiene tanto el alumno como el administrador.

El alumno puede: 

* Registrarse en el sistema
* Consultar disponibilidad de aulas (El Administrador comparte esta opción)
* Reservar aulas y Cancelar dicha reserva

El Administrador puede: 

* Aprobar o rechazar solicitudes de reserva 
* Consultar reservas activas

---

## Diagrama de Actividades

![Diagrama de Actividades](https://raw.githubusercontent.com/AndreaChk/reserva-aulas-409022921/main/img/DiagramaActividadesBooKlass.png)

En este Diagrama de Actividades se muestra la secuencia entre el alumno, el sistema y el administrador de este. El Alumno se registra, inicia sesión, consulta la disponibilidad del aula, realiza una reservación y puede cancelar dicha reservación.
El sistema recibe cada una de las peticiones del usuario pero las de realizar una reservación las envía y recibe el administrador el cual responde a dicha solicitud.
El administrador también puede cambiar la disponibilidad del aula en dado caso se cancele la reserva

---

## Diagrama Entidad-Relación

![Diagrama ER](https://raw.githubusercontent.com/AndreaChk/reserva-aulas-409022921/main/img/DiagramaERBooKlass.png)

Este diagrama muestra cómo las entidades: Alumno, Aula y Administrador tienen una relacion 1:N hacia la tabla o entidad Reserva.
Esto porque cada alumno, aula y administrador puede llegar a tener muchas reservas.
