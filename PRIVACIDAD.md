# Política de Privacidad de Ole Mis Bolos

Última actualización: 18 de diciembre de 2026

Batidoro Apps (en adelante, «el Responsable»), con domicilio en Avda. Comuneros 21, Salamanca, España, y correo electrónico de contacto batidoro@gmail.com, es responsable del tratamiento de los datos personales recogidos a través de la aplicación móvil Ole Mis Bolos (en adelante, «la Aplicación»), disponible de forma gratuita en Google Play (con suscripción anual opcional dentro de la app).

## 1. Datos que recopilamos y permisos

Para prestar sus funcionalidades principales de gestión de actuaciones y sincronización en la nube, la Aplicación trata las siguientes categorías de datos y permisos:

• Cuenta de Google y autenticación (Firebase Authentication): la Aplicación requiere iniciar sesión con tu cuenta de Google. Recibimos tu identificador de usuario (UID), nombre visible y dirección de correo electrónico para autenticar tu acceso, identificar al propietario o colaboradores de un calendario y registrar la autoría en el historial de cambios.
• Base de datos en la nube de calendarios, actuaciones, formaciones y caché (Cloud Firestore): almacenamos en la nube los calendarios compartidos, fichas de actuación (localidad, provincia, sala o lugar opcional, estado de la fecha, horarios, observaciones, formación y personal asignado por bolo —nombre, puesto y UID opcional—, identificador opcional del evento vinculado en Google Calendar y datos del gestor de contratación como nombre, teléfono y correo electrónico opcional), las plantillas de formación («Plantilla Principal» y variantes opcionales en Formación/es) y el registro de auditoría de modificaciones. El apartado Caché (salarios en euros por actuación) se almacena en Cloud Firestore bajo control de acceso exclusivo del Propietario del calendario: ni los colaboradores de solo lectura ni Google Calendar o Microsoft Outlook reciben nunca esos importes.
• Suscripción y compras (Google Play Billing): la Aplicación comprueba a través de Google Play el estado de tu suscripción anual Pro o período de prueba gratuita (historial de compras y estado de renovación), así como posibles licencias de prueba o cortesía en Cloud Firestore vinculadas a tu UID. Batidoro Apps no recibe ni almacena los datos de tu tarjeta o método de pago.
• Integración opcional con Google Calendar y Microsoft Outlook: si decides vincular, importar o sincronizar un calendario externo, la Aplicación accede a los eventos del calendario seleccionado mediante la API oficial de Google Calendar o mediante Microsoft Graph API (permisos delegados OAuth 2.0 PKCE `User.Read`, `Calendars.ReadWrite` y `offline_access`) con el único fin de mostrar tu cuenta conectada y leer, importar o sincronizar las actuaciones que solicites, incluyendo su formación y la relación de personal asignado a cada bolo (sin incluir datos salariales ni importes económicos de Caché). En el caso de Microsoft Outlook, los tokens de sesión y el correo de la cuenta vinculada se guardan cifrados localmente en tu dispositivo (Android Keystore) y nunca se comparten con terceros.
• Contactos del dispositivo (permiso opcional READ_CONTACTS): únicamente si activas las sugerencias de agenda, la Aplicación consulta localmente los contactos del teléfono para autocompletar el nombre, teléfono y correo del gestor. No subimos ni sincronizamos tu agenda completa en servidores externos; solo se guardan en una ficha los datos que decidas incorporar manualmente.
• Búsqueda de localidades y acciones externas (Teléfono, Correo, WhatsApp y Google Maps): la Aplicación no solicita permiso de ubicación del dispositivo ni accede en segundo plano a tus llamadas o mensajes. Si solicitas buscar una pedanía o localidad pequeña, el texto introducido se consulta mediante el servicio de mapas/geocodificación para sugerir la provincia. Al pulsar los botones de llamada, correo, WhatsApp o ruta en Google Maps, se abre la aplicación externa correspondiente del dispositivo con los datos de la ficha seleccionada.
• Preferencias locales y personalización: el nombre personalizado de tu agrupación, la plantilla predefinida de WhatsApp, la paleta de colores, el modo oscuro y la imagen de cabecera elegida se guardan localmente en tu dispositivo.

## 2. Finalidad y base jurídica del tratamiento

De conformidad con el Reglamento General de Protección de Datos (RGPD), tratamos los datos para:

• Prestar el servicio solicitado: gestionar tu calendario de actuaciones, las plantillas de Formación/es, el personal por bolo y el Caché privado del Propietario en Cloud Firestore en tiempo real entre dispositivos o con colaboradores autorizados (limitados a solo lectura y sin acceso a importes privados), verificar tu suscripción Pro y, si lo activas, sincronizar actuaciones y su personal asignado con Google Calendar o Microsoft Outlook (ejecución de un contrato / prestación del servicio y autorización explícita mediante consentimiento OAuth de Google o Microsoft).
• Facilitar el autocompletado desde tu agenda mediante el permiso opcional de Contactos únicamente bajo tu consentimiento expreso a través del sistema Android, que puedes revocar en cualquier momento desde los ajustes del dispositivo.
• Garantizar la seguridad, el control de acceso por usuario y la integridad de los datos en la nube (interés legítimo y cumplimiento de medidas de seguridad).

## 3. Servicios de terceros y encargados del tratamiento

La Aplicación se distribuye e integra servicios de terceros necesarios para su funcionamiento, cada uno sujeto a sus propias condiciones y políticas de privacidad:

• Google LLC (Google Play Store, Google Play Billing, Google Play Services, Google Sign-In, Firebase Authentication, Cloud Firestore, Google Calendar API y servicios de mapas/geocodificación de Android): utilizados para la distribución, gestión de suscripciones y prueba gratuita, autenticación de usuarios, base de datos sincronizada en la nube (actuaciones, Formación/es y Caché privado) y sincronización opcional de eventos con Google Calendar o rutas.
• Microsoft Corporation (Microsoft Entra ID y Microsoft Graph API): utilizados únicamente si decides vincular un calendario de Microsoft Outlook / Microsoft 365 mediante autenticación OAuth 2.0 PKCE, para identificar la cuenta conectada (`User.Read`), mantener la sesión (`offline_access`) y leer, crear o sincronizar tus calendarios y actuaciones (`Calendars.ReadWrite`).
• WhatsApp y aplicaciones de telefonía/correo del dispositivo: únicamente cuando decides iniciar una conversación, llamada o correo desde una ficha de actuación.

El uso y la transferencia por parte de la Aplicación de la información recibida de las API de Google se ajustan a la Política de Datos de Usuario de los Servicios API de Google, incluidos los requisitos de Uso Limitado (Limited Use).

## 4. Conservación y eliminación de datos

Los datos de tu calendario, fichas de actuaciones, plantillas de Formación/es, registros privados de Caché e historial permanecen almacenados en Cloud Firestore mientras mantengas activa tu cuenta y no los elimines.

• Control directo desde la app: puedes eliminar fichas de actuación, plantillas de formación o registros de caché, borrar el historial de cambios, retirar el acceso a colaboradores, desvincular Google Calendar, desconectar tu cuenta de Microsoft Outlook (eliminando los tokens guardados localmente) o cerrar sesión en cualquier momento desde la propia Aplicación.
• Revocación de permisos y borrado en Google o Microsoft: puedes revocar en cualquier momento el acceso de la Aplicación a Google y Google Calendar desde los ajustes de seguridad de tu cuenta de Google, revocar el acceso de Microsoft Outlook desde el panel de aplicaciones y privacidad de tu cuenta Microsoft (`account.microsoft.com/privacy`), y revocar el permiso de Contactos en los ajustes de Android.
• Solicitud de eliminación completa: si deseas solicitar la supresión definitiva de tu cuenta y de todos los datos asociados en Firebase Authentication y Cloud Firestore, escribe a batidoro@gmail.com indicando el correo de tu cuenta de Google y el UID mostrado en la app.

## 5. Tus derechos (RGPD)

Como usuario, puedes ejercer tus derechos de acceso, rectificación, supresión, oposición, limitación del tratamiento y portabilidad enviando un correo electrónico a batidoro@gmail.com. También tienes derecho a presentar una reclamación ante la Agencia Española de Protección de Datos (AEPD) si consideras que el tratamiento de tus datos no se ajusta a la normativa vigente.

## 6. Cambios en esta política

Batidoro Apps podrá actualizar esta Política de Privacidad para adaptarla a novedades legislativas o cambios funcionales en la Aplicación. La versión vigente estará siempre disponible en el enlace público indicado en la ficha de Google Play y dentro de la propia Aplicación.
