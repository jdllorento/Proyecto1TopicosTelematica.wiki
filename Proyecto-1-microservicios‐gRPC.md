Tópicos especiales en Telemática, período 2025-1

### Profesor:
 * Edwin Nelson Montoya
 
     * Correo: emontoya@eafit.brightspace.com

### Estudiantes:

 * Juan Diego Llorente Ortega

     * Correo: jdllorento@eafit.edu.co

 * Samuel Daza Carvajal

     * Correo: sdazac@eafit.edu.co

 * Santiago Gómez Rueda

     * Correo: sgomezr13@eafit.edu.co

# 1. Breve descripción de la actividad

Este proyecto consiste en la implementación de un sistema distribuido de microservicios que permite realizar operaciones aritméticas básicas como suma, resta y multiplicación. El sistema está compuesto por:

 * Una SPA (Single Page Application) cliente que se comunica vía HTTP/REST.

 * Un API Gateway desarrollado en FastAPI.

 * Cuatro microservicios desarrollados en Python usando gRPC.

 * Un middleware orientado a mensajes (MOM) basado en Redis, utilizado para mecanismos de failover y coordinación de tareas.

 * El sistema fue desplegado en máquinas virtuales en AWS, asignando una instancia para cada componente del sistema.

## 1.1. ¿Qué aspectos se cumplieron?

 * Comunicación REST entre cliente y API Gateway.

 * Comunicación entre microservicios usando gRPC.

 * Mecanismo de failover implementado con Redis (cola de tareas).

 * Despliegue en máquinas virtuales independientes.

 * Configuración de IPs privadas y públicas para la ejecución remota.

 * Documentación del sistema y pruebas en ejecución desde el navegador.

## 1.2. ¿Qué aspectos NO se cumplieron?

 * No se implementó una interfaz gráfica visual en el cliente SPA.

 * No se agregó autenticación ni seguridad entre servicios.

 * No se implementó un sistema de monitoreo o logging centralizado.

 * No se implementaron microservicios más elaborados

 * No se implementó replicación o medidas de persistencia (DB) para los datos

# 2. Información general de diseño de alto nivel, arquitectura, patrones, mejores prácticas utilizadas.

 * Arquitectura distribuida basada en microservicios.

 * API Gateway como punto único de entrada para el usuario.

 * Comunicación asincrónica con Redis como MOM.

 * Comunicación entre servicios con gRPC.

 * Uso de colas para tareas en espera y tolerancia a fallos.

 * Buenas prácticas de modularización y separación de responsabilidades.

# 3. Descripción del ambiente de desarrollo y técnico:

 * Lenguaje principal: Python 3.12

 * Frameworks: FastAPI, gRPC, Redis-py

 * Entorno virtual: venv

 * Herramientas: pip, Git, VSCode

 * Despliegue en VPC de AWS, grupo de seguridad para permitir el tráfico de las IPs y puertos requeridos

## Paquetes y requerimientos

 * fastapi

 * uvicorn

 * grpcio

 * grpcio-tools

 * protobuff

 * redis

## ¿Cómo ejecutar?

Instrucciones detalladas y comandos en el Readme.md de este repositorio. A rasgos generales, iniciar Redis en la máquina designada, luego los microservicios en cada máquina, luego iniciar el gateway y ya estaría listo para ejecutar solicitudes.

## Capturas de funcionamiento
![image](https://github.com/user-attachments/assets/cf15f385-499e-416a-8540-1727506f975b)
![image](https://github.com/user-attachments/assets/51b0956c-c642-4b7c-a8ed-7dbfe6a76c01)
![image](https://github.com/user-attachments/assets/7787621f-18df-4a83-8357-cb7a39c3649b)


## Parámetros configurables

 * IP del servidor Redis (host=...)

 * Puerto de cada microservicio gRPC

 * IPs de cada microservicio gRPC

 * IP pública del API Gateway para acceder desde el cliente

## Estructura de directorios simplificada

Proyecto1TopicosTelematica/

├── api_gateway/

│   └── main.py

│   └── redis_mom.py

├── microservices/

│   ├── sum_service/

│   │   └── server.py

│   ├── multiply_service/

│   │   └── server.py

│   └── ...

├── proto/

│   └── calculator.proto

│

└── README.md

# 4. Ambiente de ejecución

 * Lenguaje: Python 3.10

 * Redis: instalado en instancia EC2 (Linux)

 * Despliegue en la nube: AWS EC2

 * Cada microservicio y el gateway corren en una instancia distinta

## IPs

 * API Gateway: http://<IP-PUBLICA-GATEWAY>:8000

 * Redis: IP privada dentro del mismo VPC (172.31.xx.xx)

 * Microservicios: cada uno escucha en un puerto gRPC distinto (50051, 50052, etc.) a cada uno le corresponde la IP privada de la instancia que lo está ejecutando

 > La IP pública del gateway se asigna dinámicamente al iniciar la instancia

## Lanzar los microservicios

```console
python -m microservices.<servicio>.server
```

## Cómo usar el sistema

1. El usuario hace una solicitud REST desde navegador o Postman.

2. La solicitud llega al Gateway (Ejemplo: /multiply/6/7).

3. El Gateway llama al microservicio correspondiente vía gRPC.

4. Si el microservicio no responde, Redis guarda la tarea en cola.

5. El microservicio puede luego recuperar y procesar la tarea.

# 5. Otra información relevante

 * Se validó la tolerancia a fallos simulando la caída de un microservicio y recuperando tareas desde Redis.

 * La solución es escalable

 * Para la ejecución del sistema hay que especificar en el código las direcciones IP privadas de las máquinas virtuales

# 6. Referencias

https://grpc.io/docs/languages/python

https://fastapi.tiangolo.com/

https://redis.io/
