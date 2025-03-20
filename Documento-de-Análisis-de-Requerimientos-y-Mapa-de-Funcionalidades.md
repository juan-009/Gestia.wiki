# 1. Introducción
Este documento consolida el análisis de requerimientos del proyecto CRM modular basado en microservicios y arquitectura hexagonal. Se definen las funcionalidades clave para cada módulo del sistema (Ventas, Inventario, Servicios Comunes y MVP del Agente Virtual de IA) y se genera un mapa de funcionalidades que visualiza la estructura y las interrelaciones de los componentes. El objetivo es facilitar la comprensión integral del sistema para desarrolladores de todos los niveles y servir de base para su implementación y futuras ampliaciones.

# 2. Alcance del Proyecto y Objetivos
## Alcance del Proyecto: Crear un CRM modular que integre los siguientes módulos y servicios:

Módulo de Ventas: Gestiona el pipeline de ventas, seguimiento de leads y oportunidades, automatización de tareas y sincronización con herramientas externas.

Módulo de Inventario: Permite la gestión en tiempo real de existencias, alertas automáticas de stock bajo/caducidad, optimización predictiva y generación automática de órdenes de compra.

## Servicios Comunes:

* Autenticación: Implementa seguridad con JWT y RBAC (control de acceso basado en roles).
* API Gateway: Unifica el acceso a los distintos microservicios, maneja enrutamiento, seguridad (CORS, TLS) y balanceo de carga.
* MVP del Agente Virtual de IA: Proporciona endpoints básicos para la interacción automatizada (por ejemplo, chat y generación preliminar de reportes).

### Objetivos del Documento:

* Documentar claramente cada requerimiento funcional de los módulos.

* Establecer un mapa de funcionalidades que ilustre la interacción de los componentes del sistema.

* Servir como base para el diseño de casos de uso, diagramas de flujo y la posterior implementación del código.

# 3. Análisis de Requerimientos
## 3.1. Módulo de Ventas
Requerimientos Clave y Funcionalidades:

1. Pipeline de Ventas Inteligente:

2. Etapas: Prospección, Calificación, Propuesta, Negociación, Cierre.

3. Automatización: Recordatorios automáticos (ej.: "lead inactivo por 7 días") y envíos de propuestas.

4. Personalización: Definición de reglas de transición (ej.: aprobación obligatoria si se aplica un descuento >20%).

5. Seguimiento de Leads y Oportunidades:

6. Registro completo del historial de interacciones (correos, llamadas, reuniones, notas).

7. Sistema de scoring basado en criterios (presupuesto, urgencia, tamaño de empresa).

8. Alertas proactivas de oportunidades cercanas a fecha límite.

9. Integración con Herramientas Externas:

10. Sincronización bidireccional con LinkedIn Sales Navigator, Gmail/Outlook y calendarios.

11.Capacidad de enviar mensajes personalizados desde el CRM hacia redes sociales o correos.

## 3.2. Módulo de Inventario
### Requerimientos Clave y Funcionalidades:

1. Gestión en Tiempo Real:

2. Actualización automática de stock mediante sensores IoT (RFID, códigos QR) o entrada manual.

3. Alertas configuradas para stock bajo, caducidad próxima o productos obsoletos.

### Optimización Predictiva:

Uso de modelos de Machine Learning para predecir demanda y sugerir reabastecimiento.

Dashboards interactivos que muestren indicadores clave (rotación, costos, clasificación y ubicación de productos).

### Coordinación con Proveedores:

1. Generación automática de órdenes de compra basadas en niveles críticos de stock.

2. Sincronización con sistemas de proveedores para evitar sobrestock y optimizar los procesos de reabastecimiento.

## 3.3. Servicios Comunes
### Autenticación:

Objetivo: Permitir el inicio de sesión seguro mediante generación de tokens JWT y control basado en roles (RBAC).

### Funcionalidades:

Endpoint /auth/login para validar credenciales y emitir token.

Endpoint /auth/logout (opcional) para invalidar tokens si se requiere.

Endpoint /auth/me para consulta de información del usuario autenticado.

## API Gateway:

Objetivo: Centralizar y unificar el acceso a los microservicios, gestionando aspectos de seguridad, enrutamiento, CORS y TLS.

## Funcionalidades:

Enrutamiento basado en rutas, por ejemplo:

/ventas/* → Microservicio de Ventas.

/inventario/* → Microservicio de Inventario.

/auth/* → Servicio de Autenticación.

/agent/* → Agente Virtual de IA.

Validación del token JWT y de los parámetros de seguridad.

Balanceo de carga y monitoreo de peticiones.

## 3.4. MVP del Agente Virtual de IA
Requerimientos Clave y Funcionalidades:

### Objetivo: 

Proveer un servicio inicial (MVP) con endpoints básicos para interacción automatizada.

### Funcionalidades:

Endpoint /agent/chat que reciba un mensaje y devuelva una respuesta automatizada (inicialmente estática o basada en lógica condicional).

Endpoint /agent/report (opcional) que ofrezca un resumen o reporte preliminar de datos (simulación):

Ejemplo de respuesta:

json
{
    "reply": "Gracias por tu mensaje. Actualmente, tus ventas se encuentran en revisión y pronto tendrás un reporte actualizado."
}
# 4. Mapa de Funcionalidades
Este mapa presenta visualmente los componentes y la interrelación entre los módulos del sistema:
<code>
                          [Sistema CRM Modular]
                                   │
      ┌─────────────┬────────────┴─────────────┬─────────────┐
      ▼             ▼                          ▼             ▼
[Módulo de Ventas] [Módulo de Inventario] [Servicios Comunes] [MVP Agente Virtual]
      │                   │                    │                    │
      │                   │                    │                    │
┌─────────────┐   ┌─────────────┐        ┌─────────────┐      ┌─────────────┐
| Pipeline    |   | Gestión en  |        | Autenticación|      | /agent/chat |
| de Ventas   |   | Tiempo Real |        |  (JWT, RBAC)|      |  (Chatbot)  |
| (Etapas,    |   | (IoT, etc.) |        |              |      | /agent/report| 
| Automatización,| | Alertas y   |        | API Gateway  |      | (Opcional)  |
| Seguimiento)|   | Optimización|        | (Enrutamiento,|     └─────────────┘
└─────────────┘   | Predictiva, |        | Balanceo, etc.)  
                  | Órdenes de  |        └─────────────┘ 
                  | Compra)     |
                  └─────────────┘
      │                   │                    │                    │
┌─────────────┐   ┌─────────────┐        ┌─────────────┐      ┌─────────────┐
| Pipeline    |   | Gestión en  |        | Autenticación|      | /agent/chat |
| de Ventas   |   | Tiempo Real |        |  (JWT, RBAC)|      |  (Chatbot)  |
| (Etapas,    |   | (IoT, etc.) |        |              |      | /agent/report| 
| Automatización,| | Alertas y   |        | API Gateway  |      | (Opcional)  |
| Seguimiento)|   | Optimización|        | (Enrutamiento,|     └─────────────┘
└─────────────┘   | Predictiva, |        | Balanceo, etc.)  
                  | Órdenes de  |        └─────────────┘ 
                  | Compra)     |
                  └─────────────┘


</code>
## Descripción del Mapa:

1. Módulo de Ventas: Gestiona el ciclo de ventas, automatización de tareas, seguimiento y scoring de leads, e integración con herramientas externas.

2. Módulo de Inventario: Administra el stock en tiempo real, genera alertas y utiliza modelos predictivos para optimizar reabastecimiento, coordinándose para órdenes automáticas.

3. Servicios Comunes: Ofrece autenticación segura mediante JWT y controla el flujo de peticiones mediante el API Gateway, centralizando la comunicación entre microservicios.

4. MVP del Agente Virtual de IA: Provee interacción automatizada a través de endpoints que permiten consultar el estado de los módulos y recibir respuestas automatizadas.

# 5. Conclusiones
Este documento detalla de forma estructurada los requerimientos críticos del CRM modular con microservicios, permitiendo una visión clara de las funcionalidades a implementar.

El Mapa de Funcionalidades facilita la comprensión de cómo interactúan los distintos módulos y servicios, lo cual es fundamental para garantizar la integridad y escalabilidad del sistema.

La documentación está diseñada para ser de fácil consulta y sirve de base para el desarrollo iterativo, validación de casos de uso y elaboración de diagramas de flujo.

# 6. Referencias y Documentación Relacionada
[Documento de Casos de Uso y Diagramas de Flujo – Módulo de Ventas](https://github.com/juan-009/Gestia/wiki/M%C3%B3dulo-de-Ventas)

[Documento de Casos de Uso y Diagramas de Flujo – Módulo de Inventario](https://github.com/juan-009/Gestia/wiki/M%C3%B3dulo-de-Inventario)

[Documentación de Servicios Comunes: Autenticación y API Gateway](https://github.com/juan-009/Gestia/wiki/Documentaci%C3%B3n-de-Servicios-Comunes-y-MVP-del-Agente-Virtual)

[MVP del Agente Virtual: Endpoints y Respuesta Automatizada](https://github.com/juan-009/Gestia/wiki/MVP-del-Agente-Virtual-de-IA)

Este documento se almacenará en el repositorio central del proyecto y se actualizará conforme se realicen ajustes o se integren nuevas funcionalidades. Si surgen dudas o se requieren ampliaciones en alguna sección, se podrán generar issues para su seguimiento y revisión.

### Versión: 1.0 Fecha: 2025-20-03 Autores: Equipo de Desarrollo CRM Modular