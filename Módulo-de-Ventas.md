<html>
<body>
<!--StartFragment--><h2>Documento de Casos de Uso y Diagramas de Flujo </h2><h3>Introducción</h3><p><span>El módulo de Ventas forma parte del CRM modular y se centra en gestionar el pipeline de ventas, el seguimiento de leads y oportunidades, y la integración con herramientas externas. Los casos de uso a continuación describen, de forma detallada, las funcionalidades clave requeridas por el stakeholder. Se incluyen diagramas de flujo para visualizar el recorrido de la información y la lógica de negocio.</span></p><div></div><h2>1. Casos de Uso</h2><h3>Tabla de Casos de Uso</h3><div><div>
Caso de Uso | Descripción | Actores Involucrados | Pre-condiciones y Reglas
-- | -- | -- | --
Registrar Nuevo Lead | Permite que un vendedor ingrese la información básica de un nuevo lead en el sistema. | Vendedor, Sistema CRM | El lead no debe existir previamente en el sistema; se debe ingresar información mínima obligatoria (nombre, empresa, correo).
Actualizar Pipeline | Permite actualizar el estado de un lead a medida que avanza en el ciclo de ventas (Prospección, Calificación, Propuesta, Negociación, Cierre). | Vendedor, Sistema CRM | Se valida la transición entre etapas. Si se aplica un descuento mayor al 20%, se requiere aprobación para proceder con la actualización.
Ejecutar Scoring y Alertas | Evalúa criterios (presupuesto, urgencia, tamaño de la empresa) para asignar un puntaje al lead y dispara alertas (por inactividad o cercanía de fecha límite). | Vendedor, Sistema CRM | Es necesario disponer de información completa sobre el lead para el scoring; se configura un umbral (por ejemplo, inactividad superior a 7 días) para disparar las alertas correspondientes.
Sincronización Externa | Gestiona la integración bidireccional con herramientas externas (LinkedIn Sales Navigator, Gmail/Outlook y calendarios) para actualizar datos automáticamente. | Sistema CRM, Herramientas Externas | Se utiliza autenticación OAuth para el acceso seguro; se debe validar la integridad de los datos durante el proceso de sincronización.

</div><div></div></div><div></div><h2>2. Diagramas de Flujo</h2><h3>Caso de Uso: Registrar Nuevo Lead</h3><div><div><span></span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code>           [Inicio: Registro de Lead]
                      │
                      ▼
          [Formulario de Captura de Datos]
                      │
                      ▼
          [Validación de Información]
                   /         \
        [Datos Correctos]   [Datos Incompletos]
               │                    │
               ▼                    ▼
        [Guardar en Base de Datos] [Solicitar Corrección]
               │
               ▼
        [Enviar Confirmación al Usuario]
               │
               ▼
             [Fin]
</code></pre></div></div></div><p><span><strong>Descripción:</strong>  
Este flujo describe la captura de datos de un nuevo lead, la validación de la información ingresada, y la grabación del registro en la base de datos. Si los datos están incompletos o erróneos, se solicita al usuario la corrección antes de proceder.</span></p><div></div><h3>Caso de Uso: Actualizar Pipeline</h3><div><div><span></span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code>          [Inicio: Actualización del Pipeline]
                      │
                      ▼
         [Selección del Lead a Actualizar]
                      │
                      ▼
         [Verificación de Etapa Actual]
                      │
                      ▼
         [Selección de Nueva Etapa]
                      │
                      ▼
            [Validación de Reglas]
                   ┌───────────────┐
          (¿Descuento &gt; 20%?)    ──No──► [Aplicar Actualización Directa]
                   │ Sí
                   ▼
         [Requiere Aprobación Adicional]
                   │
                   ▼
          [Aprobación Confirmada en Sistema]
                   │
                   ▼
           [Actualizar en Base de Datos]
                   │
                   ▼
         [Confirmación de la Actualización]
                   │
                   ▼
                  [Fin]
</code></pre></div></div></div><p><span><strong>Descripción:</strong>  
El flujo para actualizar el pipeline incluye la selección del lead, la verificación de la etapa actual y la elección de la nueva etapa. Se valida si existe alguna regla especial (por ejemplo, descuento mayor al 20%), que en ese caso requiere aprobación antes de guardar los cambios.</span></p><div></div><h3>Caso de Uso: Ejecutar Scoring y Alertas</h3><div><div><span></span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code>             [Inicio: Ejecutar Scoring]
                      │
                      ▼
       [Recopilar Datos del Lead (presupuesto, urgencia, tamaño)]
                      │
                      ▼
         [Calcular Puntaje del Lead mediante Algoritmo]
                      │
                      ▼
            [Evaluar Puntaje vs Umbral de Prioridad]
                    /   │    \
               (Bajo)  (Alto)  (Inactivo &gt; 7 días)
                      │          │
                      ▼          ▼
         [No Disparar Alerta]   [Disparar Alerta Proactiva]
                      │
                      ▼
         [Actualizar Información en la Base de Datos]
                      │
                      ▼
                    [Fin]
</code></pre></div></div></div><p><span><strong>Descripción:</strong>  
Se calcula un puntaje para el lead en función de criterios clave. Comparando el puntaje con un umbral predefinido, el sistema decide si debe disparar una alerta para el seguimiento. Además, se verifica la inactividad del lead y se notifican alertas si han pasado más de 7 días sin actividad.</span></p><div></div><h3>Caso de Uso: Sincronización Externa</h3><div><div><span></span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code>           [Inicio: Sincronización Externa]
                      │
                      ▼
      [Detectar Evento/Acción de Sincronización]
                      │
                      ▼
          [Iniciar Autenticación vía OAuth]
                      │
                      ▼
     [Conectar a API Externa (Gmail/LinkedIn/Calendarios)]
                      │
                      ▼
         [Enviar y Recibir Datos Actualizados]
                      │
                      ▼
         [Validar Integridad de los Datos Recibidos]
                      │
                      ▼
       [Actualizar Información en Sistema CRM]
                      │
                      ▼
        [Enviar Notificación de Sincronización]
                      │
                      ▼
                    [Fin]
</code></pre></div></div></div><p><span><strong>Descripción:</strong>  
Este diagrama ilustra el proceso de sincronización con sistemas externos. Se inicia con la detección de un evento, se autentica mediante OAuth, se conecta a la API externa para enviar y recibir datos, y se valida la integridad de la información antes de actualizar el sistema CRM.</span></p><div></div><h2>3. Revisión y Consolidación</h2><ul><li><p><span><strong>Colaboración:</strong>  
Cada uno de los responsables ha revisado y aportado comentarios en tiempo real en el documento colaborativo.</span></p></li><li><p><span><strong>Ajustes:</strong>  
Se han incluido las pre-condiciones necesarias (como la validación de datos y reglas de aprobación) y se han detallado las automatizaciones (como alertas por inactividad y validación de integridad en la sincronización).</span></p></li><li><p><span><strong>Publicación:</strong>  
Este documento y los diagramas de flujo se han subido al repositorio central del proyecto y se han compartido en el canal de comunicación para su revisión final.</span></p></li></ul><div></div><h2>Conclusión</h2><p><span>Con este documento consolidado de casos de uso y diagramas de flujo para el módulo de Ventas, el equipo tiene una guía clara y detallada para comenzar con la implementación de las funcionalidades. Toda la información está diseñada para ser accesible y comprensible, asegurando que tanto desarrolladores experimentados como principiantes puedan seguir el proceso.</span></p><!--EndFragment-->
</body>
</html>