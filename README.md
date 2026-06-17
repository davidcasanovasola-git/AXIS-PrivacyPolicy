# AXIS-PrivacyPolicy

# Política de Privacidad de AXIS (Extensión de Chrome)

**Última actualización:** 17 de junio de 2026

Esta Política de Privacidad describe detalladamente cómo la extensión de navegador **AXIS** (ID: `ebphoedpeeohoaljhdgfbldnbkhnkkmc`) recopila, gestiona, almacena, transmite y comparte los datos de los usuarios. 

AXIS es una herramienta de software para uso interno corporativo en proyectos de **BPO (Business Process Outsourcing) de Telecomunicaciones dentro de la organización**. Su propósito es la automatización de flujos de trabajo repetitivos, la conciliación de información y la mejora del rendimiento operativo.

---

## 1. Declaración de Recopilación y Procesamiento de Datos
Para garantizar la operatividad de sus funciones de automatización e integración empresarial, AXIS procesa información de navegación y de identificación técnica. 

### A. Datos procesados localmente (sin transmisión externa)
*   **Credenciales y Sesiones:** Datos de inicio de sesión y tokens de sesión de portales corporativos y sistemas de destino específicos (como plataformas CRM y de logística autorizadas). Se procesan en memoria local exclusivamente para automatizar el inicio de sesión y evitar desconexiones.
*   **Contenido de Sitios Web:** Elementos y datos de formularios de los portales de trabajo donde se inyectan los scripts de contenido (por ejemplo, incidencias de soporte o datos de logística). Se procesan en tiempo real para agilizar tareas repetitivas.

### B. Datos recopilados y transmitidos (Telemetría y Analíticas)
La extensión recopila y transmite ciertos registros de uso y telemetría a la plataforma en la nube **Microsoft Power Platform / Dataverse** bajo el inquilino seguro (tenant) corporativo de la organización. Los datos transmitidos son:
1.  **Identificadores de Usuario:**
    *   Nombre de usuario local del sistema operativo (obtenido localmente vía comunicación nativa para auditar el equipo de trabajo).
    *   Nombre de usuario de la herramienta AXIS corporativa.
2.  **Métricas de Uso y Rendimiento (Analytics):**
    *   Rutas de las páginas internas del entorno AXIS visitadas.
    *   Duración de las visitas en cada pantalla.
    *   Identificador único de sesión (Session ID).
    *   Versión activa de la extensión para auditoría y cumplimiento de seguridad.
3.  **Métricas Operativas de Negocio:**
    *   Tiempos de gestión media de llamadas o transacciones (TMO / Tiempo Medio de Operación) en portales específicos corporativos.
    *   Identificadores numéricos de incidencias o casos procesados para la conciliación automática en CRM corporativos.
4.  **Configuración de Roles:**
    *   Roles de usuario y mapeos de permisos para verificar autorizaciones internas.

---

## 2. Justificación de Permisos Solicitados (`manifest.json`)
De acuerdo con el principio de limitación y transparencia de la Chrome Web Store, detallamos el uso de cada permiso solicitado:

*   **`storage` y `unlimitedStorage`:** Permiten almacenar de forma persistente y local la configuración de la extensión, preferencias del usuario y cachés de rendimiento en el espacio aislado del navegador (`chrome.storage.local`).
*   **`cookies`:** Permite comprobar la existencia de sesiones activas en portales de trabajo autorizados, previniendo la expiración de sesiones durante ejecuciones largas de automatización.
*   **`nativeMessaging`:** Permite la comunicación bidireccional local con la aplicación de escritorio **AXISHost** (desplegada en el equipo del usuario) para obtener el nombre de usuario local del sistema y coordinar ejecuciones locales seguras.
*   **`tabs`, `scripting` y `declarativeNetRequest`:** Necesarios para inyectar los scripts puente y de soporte en los portales específicos configurados. Esto habilita la lectura de campos de entrada y la automatización del llenado de formularios corporativos.
*   **`downloads`:** Permite descargar de forma automática reportes e informes de rendimiento de red o de negocio a la carpeta de descargas del usuario.
*   **`clipboardWrite`:** Permite copiar códigos de autenticación 2FA corporativos o textos de utilidad al portapapeles para facilitar la labor del agente.
*   **Permisos de Host (`<all_urls>` y dominios específicos corporativos autorizados):** Necesarios para establecer conexiones de red cifradas seguras (HTTPS) con la API de Power Automate y con los portales de trabajo correspondientes sobre los que se ejecutan los scripts de automatización sin restricciones de CORS.

---

## 3. Destinatarios y Compartición de Datos
*   **Alojamiento de los Datos:** Todos los datos transmitidos se envían de forma cifrada (HTTPS) a los flujos de automatización de **Microsoft Power Automate** y se guardan en bases de datos de **Microsoft Dataverse** asociadas al entorno empresarial seguro y cerrado de la organización.
*   **Terceros:** **No compartimos, vendemos, alquilamos ni divulgamos** los datos de los usuarios con ninguna empresa externa, proveedores de publicidad ni terceras partes ajenas a la organización. 
*   **Uso Limitado (Limited Use):** La recopilación y el uso de los datos se limitan estrictamente a la funcionalidad principal de soporte corporativo y optimización operativa, de acuerdo con la política de datos del programa de desarrolladores de Chrome Web Store.

---

## 4. Retención de Datos y Control del Usuario
*   **Eliminación de datos locales:** Al desinstalar la extensión, todos los datos locales almacenados en el navegador del usuario a través de `chrome.storage` se eliminan de forma inmediata y definitiva.
*   **Retención en Dataverse:** Los registros de auditoría y telemetría de rendimiento almacenados en el entorno Dataverse corporativo se retienen únicamente durante el tiempo necesario para fines de control de versiones, reporte de TMO y análisis interno de la operación.

---

## 5. Contacto y Soporte
Para cualquier consulta relacionada con esta política, soporte técnico o el tratamiento de datos dentro de la extensión AXIS, los usuarios pueden dirigirse al departamento interno de soporte de herramientas de BPO de la organización o mediante el correo electrónico del desarrollador provisto en la ficha técnica del Chrome Web Store.
