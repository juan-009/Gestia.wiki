# 1. Documento de Diseño Arquitectónico
1.1 Introducción
El proyecto CRM Modular se basa en una arquitectura de microservicios que sigue la filosofía hexagonal. Este enfoque nos permite separar la lógica de negocio (núcleo de dominio) de las dependencias externas (adaptadores como APIs REST, bases de datos, mensajería, etc.). Entre las principales ventajas se encuentran mayor escalabilidad, facilidad de mantenimiento y la posibilidad de intercambiar adaptadores sin impactar en el dominio central.

1.2 Principios Arquitectónicos
### Arquitectura Hexagonal: 
Cada microservicio se estructura en tres grandes componentes:

Dominio: La lógica de negocio y las reglas centrales (entidades, casos de uso, servicios de aplicación).

Adaptadores de Entrada: Interfaces para recibir peticiones (APIs REST/GraphQL, endpoints web).

Adaptadores de Salida: Conectores para persistencia, mensajería (Kafka/RabbitMQ), llamadas a servicios externos, etc.

Microservicios Independientes: Definición de servicios independientes para los módulos:

Ventas: Gestiona el pipeline, scoring, seguimiento de leads y la integración con herramientas externas.

Inventario: Maneja la actualización de stock en tiempo real, alertas, optimización predictiva y coordinación con proveedores.

Autenticación: Provee la seguridad mediante JWT, implementando roles y políticas RBAC.

Agente Virtual (MVP): Servicio inicial para la interacción automatizada y generación de respuestas.

Infraestructura y Orquestación: Uso de contenedores Docker para empaquetar nuestros microservicios, orquestados en un cluster de Kubernetes (Minikube para desarrollo) para facilitar despliegue y escalabilidad.

Bases de Datos: PostgreSQL se utilizará para manejar operaciones transaccionales (por ejemplo, ventas, órdenes) y MongoDB para almacenar datos con estructura variable o datos no estructurados (historiales de interacciones, logs de big data).

1.3 Decisiones Técnicas
Lenguaje y Framework: Utilizamos FastAPI debido a su alto rendimiento, simplicidad y capacidad asíncrona, facilitando la generación de documentación automática (Swagger/OpenAPI) y la integración con librerías modernas.

Contenedorización y Orquestación: Cada microservicio se empaquetará en una imagen Docker. Se utilizará Kubernetes (o Minikube en entornos de pruebas) para gestionar la orquestación de contenedores, garantizando el despliegue de múltiples instancias y alta disponibilidad.

Comunicación entre Servicios: Se emplearán APIs REST para la comunicación sincrónica. Asimismo, consideramos la integración de sistemas de mensajería (como Kafka o RabbitMQ) para tareas asíncronas o procesamiento en segundo plano.

## Estructura de Carpetas (Ejemplo para un Microservicio con FastAPI):
<code>

├── app/
│   ├── dominio/          # Entidades y lógica de negocio
│   ├── aplicacion/       # Casos de uso y servicios de aplicación
│   ├── infraestructura/  # Adaptadores externos (persistencia, mensajería)
│   └── interfaces/       # Controladores y endpoints HTTP
├── tests/                # Pruebas unitarias e integrales
├── Dockerfile
├── requirements.txt
└── README.md

</code>
1.4 Conclusiones y Siguientes Pasos
Este diseño nos proporciona una base sólida para desarrollar cada microservicio de manera independiente, asegurando que cada componente del sistema pueda evolucionar sin afectar el núcleo de la aplicación. El siguiente paso es preparar el esqueleto de cada servicio utilizando la estructura de carpetas definida y proceder con la implementación de las funcionalidades básicas (Día 4 y siguientes).

# 2. Diagrama de Arquitectura Global
A continuación se presenta un diagrama de arquitectura representado en ASCII. Este diagrama puede exportarse en formato PDF o PNG para integrarse en el repositorio de documentación:

<code>
                             ┌────────────────────────┐
                             │  Sistema CRM Modular   │
                             │ Arquitectura Hexagonal │
                             └────────────┬───────────┘
                                          │
           ┌──────────────────────────────┴──────────────────────────────┐
           ▼                                                             ▼
 ┌───────────────────┐                                          ┌─────────────────┐
 │ Microservicio     │                                          │ Microservicio   │
 │ de Ventas         │                                          │ de Inventario   │
 │  (FastAPI)        │                                          │   (FastAPI)     │
 └─────────┬─────────┘                                          └───────┬─────────┘
           │                                                            │
           ▼                                                            ▼
 ┌───────────────────┐                                          ┌───────────────────┐
 │ Dominio: Lógica   │                                          │ Dominio: Lógica   │
 │ de Ventas         │                                          │ de Inventario     │
 │ (Entidades, Casos │                                          │ (Sensores, reglas │
 │  de Uso, etc.)    │                                          │ de Stock, etc.)   │
 └─────────┬─────────┘                                          └─────────┬─────────┘
           │                                                              │
           ▼                                                              ▼
 ┌───────────────────┐                                          ┌───────────────────┐
 │ Adaptadores de    │                                          │ Adaptadores de    │
 │ Entrada/Salida    │                                          │ Entrada/Salida    │
 │ (APIs, BD, MQ)    │                                          │ (APIs, IoT, BD)   │
 └───────────────────┘                                          └───────────────────┘
           │                                                             │
           ▼                                                             ▼
 ┌─────────────────────────────────────────────────────────────────────────────────────────┐
 │  API Gateway (Kong/Nginx/Ingress en Kubernetes)                                         │
 │  - Enrutamiento: /ventas → Microservicio de Ventas                                      │
 │                  /inventario → Microservicio de Inventario                              │
 │                  /auth       → Servicio de Autenticación                                │
 │                  /agent      → Agente Virtual de IA                                     │
 │  - Seguridad: Validación JWT, TLS, CORS                                                 │
 └─────────────────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │ Servicios Comunes      │
                 │ - Autenticación        │
                 │   (JWT, RBAC)          │
                 │ - Agente Virtual (MVP) │
                 └────────────────────────┘
                              │
                              ▼
           ┌──────────────────────────────┐
           │ Bases de Datos y Otros       │
           │ - PostgreSQL (Transaccional) │
           │ - MongoDB (No estructurado)  │
           └──────────────────────────────┘


</code>

# 3. Actualización: 
Se actualizará conforme se vayan tomando nuevas decisiones o se integren nuevos módulos, permitiendo la trazabilidad de la evolución del sistema.
# 4. Resumen
* La estructura global del sistema basado en microservicios utilizando la arquitectura hexagonal.

* Las decisiones técnicas sobre frameworks, contenedorización, orquestación y bases de datos.

* El diagrama de arquitectura que ilustra visualmente el flujo y la interacción entre microservicios (Ventas, Inventario, Autenticación, Agente Virtual), canalizados a través de un API Gateway y persistidos en PostgreSQL y MongoDB.