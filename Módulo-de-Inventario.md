<html>
<body>
<!--StartFragment--><h1>Documento de Casos de Uso y Diagramas de Flujo</h1><h2>Módulo de Inventario</h2><h3>Introducción</h3><p><span>El Módulo de Inventario forma parte integral del CRM modular y se encarga de gestionar en tiempo real las existencias de productos, facilitar la actualización automática mediante tecnologías IoT, optimizar la demanda a través de modelos predictivos y coordinar pedidos con proveedores. A continuación se detallan los casos de uso clave requeridos por el stakeholder, junto con diagramas de flujo que ilustran la lógica y procesos del negocio.</span></p><div></div><h2>1. Casos de Uso</h2><h3>Tabla de Casos de Uso</h3><div><div>
Caso de Uso | Descripción | Actores Involucrados | Pre-condiciones y Reglas
-- | -- | -- | --
Actualizar Inventario | Permite actualizar automáticamente los niveles de stock a partir de datos recibidos de sensores IoT (RFID, códigos QR) o mediante entrada manual por operadores en el almacén. | Operador de Almacén, Sistema IoT, Sistema Inventario | Debe haber conexión activa con dispositivos IoT; los datos recibidos deben ser validados antes de actualizar la base de datos.
Generar Alerta de Stock Bajo y Caducidad | Detecta productos con stock bajo, próximos a caducar o que se han vuelto obsoletos, y notifica a los operadores para la toma de acciones correctivas. | Sistema Inventario, Operador de Almacén | Es necesario contar con datos actualizados; se han establecido umbrales predefinidos para el stock mínimo y fechas de caducidad para cada producto.
Ejecutar Optimización Predictiva | Utiliza modelos de Machine Learning para analizar datos históricos y actuales, con el fin de predecir la demanda de productos y sugerir reabastecimientos oportunos. | Sistema Inventario, Sistema ML, Analista de Inventario | Se requiere disponer de un historial robusto de datos, condiciones de operación estables y parámetros configurados en el modelo predictivo.
Generar Orden de Compra Automática | Al detectar niveles mínimos de stock, el sistema genera de forma automática una orden de compra y la envía a los proveedores, coordinándose con sistemas externos para evitar sobrestock. | Sistema Inventario, Proveedor, Operador de Almacén | La orden se activa cuando los niveles de stock caen por debajo del umbral; se debe validar la integridad de los datos y cumplir las reglas de sincronización con proveedores.

</div><div></div></div><div></div><h2>2. Diagramas de Flujo</h2><h3>Caso de Uso: Actualizar Inventario</h3><p><span>Este flujo describe el proceso mediante el cual el sistema actualiza los niveles de inventario usando datos provenientes de dispositivos IoT o de entradas manuales.</span></p><div><div><span></span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code>          [Inicio: Actualización de Inventario]
                    │
                    ▼
         [Recepción de Datos de IoT o Entrada Manual]
                    │
                    ▼
             [Validar Datos Recibidos]
                 /           \
       [Datos Validados]     [Datos Erróneos]
                 │                    │
                 ▼                    ▼
     [Actualizar Niveles de Stock]  [Solicitar Reenvío de Datos]
                 │
                 ▼
        [Registrar Evento en Historial]
                 │
                 ▼
               [Fin]
</code></pre></div></div></div><p><span><strong>Descripción:</strong>  
El proceso comienza al recibir datos de sensores o por captura manual, se valida la información recibida y, si es correcta, se actualizan los niveles de stock en la base de datos; en caso de error, se solicita la corrección de los datos.</span></p><div></div><h3>Caso de Uso: Generar Alerta de Stock Bajo y Caducidad</h3><p><span>Este flujo detalla cómo el sistema detecta situaciones críticas (stock bajo, caducidad próxima o productos obsoletos) y alerta al operador para que tome acciones.</span></p><div><div><span></span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code>           [Inicio: Monitoreo de Inventario]
                     │
                     ▼
          [Revisión de Datos Actualizados]
                     │
                     ▼
           [Comparar Niveles con Umbrales]
                     │
          ┌───────────┼───────────┐
          │           │           │
         (Normal)  (Stock Bajo)  (Caducidad/Obsolescencia)
          │           │           │
          ▼           ▼           ▼
     [No Acción]  [Generar Alerta] [Generar Alerta]
                     │
                     ▼
           [Notificar al Operador]
                     │
                     ▼
                   [Fin]
</code></pre></div></div></div><p><span><strong>Descripción:</strong>  
El sistema revisa continuamente los datos del inventario y, al encontrar niveles por debajo de los umbrales o fechas próximas de caducidad, genera una alerta que se notifica al operador para que realice la gestión necesaria.</span></p><div></div><h3>Caso de Uso: Ejecutar Optimización Predictiva</h3><p><span>Este flujo muestra el proceso mediante el cual el sistema utiliza datos históricos y actuales para predecir la demanda de productos y sugerir acciones de reabastecimiento.</span></p><div><div><span></span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code>            [Inicio: Optimización Predictiva]
                     │
                     ▼
         [Recopilar Datos Históricos y de Inventario]
                     │
                     ▼
         [Ejecutar Modelo de Machine Learning]
                     │
                     ▼
         [Obtener Indicadores de Demanda]
                  /       │       \
           (Demanda Baja) (Demanda Alta) (Incertidumbre)
                  │            │
                  ▼            ▼
    [Sugerir Reabastecimiento] [Mandar Alerta de Agotamiento]
                     │
                     ▼
                   [Fin]
</code></pre></div></div></div><p><span><strong>Descripción:</strong>  
El sistema captura datos relevantes y ejecuta un modelo predictivo para evaluar la demanda. Dependiendo del resultado, puede sugerir reabastecimiento o emitir alertas de posibles agotamientos.</span></p><div></div><h3>Caso de Uso: Generar Orden de Compra Automática</h3><p><span>Este flujo detalla cómo, al identificar niveles de inventario críticos, el sistema automatiza el proceso de generación y envío de órdenes de compra a los proveedores.</span></p><div><div><span></span></div><div class="rounded-b-xl bg-background-static-850 px-4 pb-1.5 dark:bg-background-static-900"><div><pre><code>         [Inicio: Verificación de Niveles de Stock]
                     │
                     ▼
         [Detectar Stock por Debajo del Umbral]
                     │
                     ▼
        [Generar Orden de Compra Automática]
                     │
                     ▼
         [Enviar Orden al Proveedor o Sistema Externo]
                     │
                     ▼
         [Confirmar Envío y Actualizar Historial]
                     │
                     ▼
                   [Fin]
</code></pre></div></div></div><p><span><strong>Descripción:</strong>  
Cuando el sistema detecta que el inventario de un producto ha caído por debajo del nivel mínimo configurado, automáticamente se crea una orden de compra, se envía al proveedor y se registra el evento en el historial para seguimiento.</span></p><div></div><h2>3. Revisión y Consolidación</h2><ul><li><p><span><strong>Colaboración:</strong>  
Los responsables y operadores del Módulo de Inventario han validado y ajustado este documento, asegurándose de que los procesos y decisiones estén claros y cubran todos los requerimientos del stakeholder.</span></p></li><li><p><span><strong>Publicación:</strong>  
Este documento y los diagramas se han subido al repositorio central del proyecto, en la sección de documentación, para referencia y consulta durante el desarrollo.</span></p></li></ul><div></div><h2>Conclusión</h2><p><span>Con este documento consolidado de casos de uso y diagramas de flujo para el Módulo de Inventario, el equipo cuenta con una guía clara y detallada para la implementación de las funcionalidades críticas. La estructura aquí planteada hace que sea sencillo para cualquier desarrollador seguir la lógica y los procesos, garantizando la correcta integración de las actualizaciones en tiempo real, alertas automáticas, optimización predictiva y coordinación con proveedores.</span><!--EndFragment-->
</body>
</html>