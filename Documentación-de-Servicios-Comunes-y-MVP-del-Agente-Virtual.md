
# I. Servicio de Autenticación
## Objetivo
Proveer un mecanismo seguro para que los usuarios del CRM se autentiquen y obtengan un token (JWT) que permita el acceso a los demás microservicios. Además, definir roles (RBAC) que permitan restringir el acceso según el perfil del usuario.

Endpoints Propuestos
POST /auth/login

Descripción: Recibe credenciales (usuario y contraseña) y, si son correctas, genera y devuelve un token JWT.

Request Body:
{
    "username": "usuario@example.com",
    "password": "contraseña123"
}
Response (éxito):

json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6..."
}
POST /auth/logout (opcional)

### Descripción: Permite invalidar el token actual, si se requiere (según la estrategia de manejo de sesiones).

### Nota: En implementaciones basadas en JWT sin estado, esta funcionalidad se puede manejar con listas de revocación o con expiración corta.

GET /auth/me

### Descripción: Devuelve la información del usuario autenticado, validando el token enviado en la cabecera Authorization: Bearer token.

## Flujo de Autenticación – Diagrama de Flujo (ASCII)
<code>             
 [Inicio: Usuario se autentica]
                         │
                         ▼
         [Enviar Credenciales a /auth/login]
                         │
                         ▼
              [Validar Credenciales en BD]
                    /           \
         [Credenciales Válidas]   [Credenciales Inválidas]
                    │                       │
                    ▼                       ▼
   [Generar Token JWT con Roles y Permisos]  [Enviar Error 401]
                    │
                    ▼
         [Devolver Token al Cliente]
                    │
                    ▼
       [Cliente almacena token y lo usa en futuras peticiones]
                    │
                    ▼
                  [Fin]
</code>

            


### Notas Técnicas
Utilizar librerías como PyJWT (si se usa Python/FastAPI) para la generación y validación de JWT.

Establecer un tiempo de expiración razonable y, de ser posible, incorporar un mecanismo de refresco de token.

Implementar protección de endpoints (middleware) que verifique la validez y los roles del token antes de permitir el acceso a recursos sensibles.

# II. API Gateway
## Objetivo
El API Gateway actuará como puerta de entrada unificada al conjunto de microservicios del CRM. Su función es enrutar las solicitudes a los servicios correspondientes (por ejemplo, /ventas, /inventario, /auth y /agent), gestionar la autenticación, CORS, TLS y, en algunos casos, realizar balanceo de carga.

Características y Funcionalidades
Enrutamiento: Mapear rutas como:

/ventas/* → Microservicio de Ventas

/inventario/* → Microservicio de Inventario

/auth/* → Servicio de Autenticación

/agent/* → Agente Virtual de IA

Autenticación Centralizada: El API Gateway puede validar el token JWT presente en las cabeceras antes de reenrutar la solicitud, o delegarlo al microservicio correspondiente si se maneja allí.

Seguridad: Implementar TLS para cifrado en tránsito y configuraciones de CORS para permitir o restringir acceso.

Balanceo de Carga y Monitoreo: Integrar políticas de balanceo (si se usa en un entorno Kubernetes, por ejemplo, mediante Ingress Controller, Kong o Nginx) y monitoreo de las peticiones.

Ejemplo de Configuración Simplificada (Pseudo YAML para Nginx Ingress o Kong)
yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: crm-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  rules:
  - host: crm.example.com
    http:
      paths:
      - path: /ventas(/|$)(.*)
        pathType: Prefix
        backend:
          service:
            name: ventas-service
            port:
              number: 80
      - path: /inventario(/|$)(.*)
        pathType: Prefix
        backend:
          service:
            name: inventario-service
            port:
              number: 80
      - path: /auth(/|$)(.*)
        pathType: Prefix
        backend:
          service:
            name: auth-service
            port:
              number: 80
      - path: /agent(/|$)(.*)
        pathType: Prefix
        backend:
          service:
            name: agent-service
            port:
              number: 80
<code>
Diagrama de Flujo del API Gateway (ASCII)
         [Cliente realiza solicitud a crm.example.com]
                        │
                        ▼
                 [API Gateway recibe petición]
                        │
                        ▼
         [Verificación de Token y CORS/TLS]
                        │
                        ▼
       [Enrutamiento de la Solicitud según Ruta]
            ┌──────────────┬─────────────┐
            │              │             │
            ▼              ▼             ▼
   [Redirigir a /ventas] [Redirigir a /inventario] [Redirigir a /auth /agent]
                        │
                        ▼
      [Respuesta del Service enviada al API Gateway]
                        │
                        ▼
                  [Respuesta enviada al Cliente]

