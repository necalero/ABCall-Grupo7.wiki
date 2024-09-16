# MISW4202-SEMANA 6

En esta sección se recopilan las Historias de Arquitectura relacionadas con el atributo de calidad **seguridad**. Cada historia está diseñada para abordar diferentes aspectos de la seguridad en el sistema.

| Código |Nombre | Descripción |
|-------------------|----------------------|---------------------|
| HU01  | Detección y bloqueo de suplantación de identidad | Como un cliente, cuando intento acceder a mi cuenta en el portal de clientes, dado que el sistema esté funcionando correctamente, quiero que el sistema detecte y bloquee intentos de suplantación de identidad o accesos desde ubicaciones no reconocidas, para proteger mis datos personales. Esto debe suceder el 100% de las veces.|
| HU02  | Registro de Solicitud de Cancelación | Como un cliente, cuando realizo una solicitud de cancelación de mi contrato, dado que el sistema opera correctamente, quiero que quede constancia de la fecha y hora en la que realicé mi solicitud, para evitar que la empresa niegue haber recibido mi solicitud. Esto debe suceder el 100% de las veces. |
| HU03  | Registro de actividades del agente | Como un supervisor del call center cuando un agente resuelve una solicitud de soporte, dado que el sistema registra todas las actividades, quiero que cada acción realizada por los agentes quede registrada con detalles como fecha, hora y usuario, para evistar que los agentes nieguen haber realizado determinadas acciones. Esto debe sceder el 100% de las veces. |
| HU04  | Registro de llamadas telefónicas | Como cliente, cuando un agente tenga una interacción por medio de llamada con uno de mis usuarios, dado que el sistema opera correctamente, quiero que todas las llamadas sean grabadas y almacenadas para tener registro de la interacción y que no haya negación por parte de los usuarios o los agentes. Esto debe suceder el 100% de las veces |
| HU05  | Confidencialidad de información del cliente | Como cliente, cuando envíe información a ABCall acerca de mis productos o usuarios, dado que el sistema opera normalmente, quiero que solo las personas autorizadas puedan ver esta información para mantener la confidencialidad de la información dada. Esto debe suceder el 100% de las veces. |
| HU06  | Auditoría de accesos no autorizados|Como un administrador de seguridad de ABCall, Cuando un agente o usuario intente acceder a áreas o información para las cuales no tiene permisos. Dado que El sistema está funcionando correctamente.    Quiero que el sistema audite y registre automáticamente estos intentos fallidos, incluyendo la fecha, hora, y el usuario que intentó realizar el acceso no autorizado.    Para Poder identificar y tomar medidas contra posibles ataques internos o brechas de seguridad.  Esto debe suceder el 100% de las veces.|
| HU07  | Encriptación de Datos Personales |  |
| HU08  |Notificación de intentos fallidos de acceso |  |
| HU09  | Gestión de PQRs Segura  |Como gestor de call center de ABCall, cuando se reciba un PQR por correo electrónico dado que el sistema opera normalmente, quiero que estos PQRs se procesen de manera segura mediante mecanismos de validación y encriptación, para evitar alteraciones en el contenido o suplantaciones. Esto debe suceder en menos de 0.5 segundos. |
| HU10  | Tasa de incidentes de Seguridad | Como director de ABCall, cuando se registren incidentes de seguridad con el servicio dado que el sistema opera normalmente, quiero que la tasa de incidentes por vulneraciones de seguridad se mantenga por debajo del 2% para garantizar la confianza de los clientes en la seguridad de nuestros servicios. Esto debe ocurrir el 100% de las veces.|
| HU11  | Seguridad en reportes bajo alta demanda | Como cliente de ABCall, cuando solicite varios reportes dado que el sistema opera en alta demanda, quiero que se asegure la integridad de los reportes procesados bajo estas condiciones para evitar alteraciones o accesos no autorizados durante los picos de carga. Esto debe suceder durante 30 minutos.|
| HU12  | Manejo seguro de llamadas | Como gestor del call center de ABCall, cuando se reciban llamadas de los usuarios dado que el sistema opera normalmente, quiero asegurar que cada llamada sea autenticada y encriptada para evitar suplantaciones y mantener la confidencialidad de la información del cliente, para que se garantice la seguridad y privacidad de las llamadas. Esto debe suceder el 100% de las veces.|


---

Estas historias de arquitectura ayudan a definir y garantizar la **seguridad** del sistema en diversas situaciones y escenarios.
[Home](https://github.com/necalero/ABCall-Grupo7/wiki)