## Descripción general

Este sistema está diseñado como una arquitectura distribuida basada en microservicios, donde cada operación matemática (suma, resta, multiplicación, etc.) es un servicio independiente. La comunicación entre componentes se realiza utilizando gRPC para eficiencia y rendimiento. Además, se integra Redis como Middleware Orientado a Mensajes (MOM), permitiendo desacoplar la lógica de ejecución mediante colas de tareas.

## Componentes

<html>
<body>
<!--StartFragment--><html><head></head><body>
Componente | Descripción
-- | --
🧠 API Gateway | Expuesto públicamente, recibe solicitudes REST desde el cliente (FastAPI).

⚙️ Microservicios | Servicios individuales que ejecutan operaciones específicas (gRPC).

📬 Redis MOM | Middleware que gestiona las colas de tareas y pub/sub para los servicios.

☁️ Infraestructura | Desplegado en instancias EC2 en AWS, conectadas mediante IPs privadas.

</body></html><!--EndFragment-->
</body>
</html>
