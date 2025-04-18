## Descripción general

Este sistema está diseñado como una arquitectura distribuida basada en microservicios, donde cada operación matemática (suma, resta, multiplicación, etc.) es un servicio independiente. La comunicación entre componentes se realiza utilizando gRPC para eficiencia y rendimiento. Además, se integra Redis como Middleware Orientado a Mensajes (MOM), permitiendo desacoplar la lógica de ejecución mediante colas de tareas.

## Componentes

<html>
<body>
<!--StartFragment--><html><head></head><body>

 API Gateway | Expuesto públicamente, recibe solicitudes REST desde el cliente (FastAPI).

 Microservicios | Servicios individuales que ejecutan operaciones específicas (gRPC).

 Redis MOM | Middleware que gestiona las colas de tareas para los servicios.

 Infraestructura | Desplegado en instancias EC2 en AWS, conectadas mediante IPs privadas.

</body></html><!--EndFragment-->
</body>
</html>

## Flujo de comunicación


![Arquitectura_distribuida (1)](https://github.com/user-attachments/assets/b9bd68f0-309f-4fbc-bd26-76964caf5151)

 * El cliente manda una solicitud al Gateway, este redirige la llamada al microservicio correspondiente (gRPC) cumpliendo con el aspecto de arquitectura distribuida en que el cliente no sabe dónde están los recursos y es como si fuera un único hardware.
 * Si el servicio requerido no está disponible el mensaje de la solicitud se encola y al volver a estar disponible se consulta esta cola y procesa la solicitud, se mete a una cola de solicitudes atendidas que posteriormente puede consultar el cliente.
 * Las VMs se comunican entre sí mediante IPs privadas en una VPC.
 * El gateway es el único expuesto al público (HTTP puerto 8000).
 * Los microservicios solo aceptan conexiones gRPC desde el gateway.