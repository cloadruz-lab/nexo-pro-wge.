# NEXO PRO — WAKANDA GLOBAL EMPIRE

Proyecto inicial de tienda PWA y panel de administración con identidad visual negro/dorado.

## Incluye
- Catálogo de productos y categorías editables.
- Carrito con cantidades y cálculo automático.
- Registro/inicio de sesión de demostración local.
- Registro de pedidos y vista de pedidos del cliente.
- Panel de administración local: productos, inventario, categorías y estados de pedido.
- Caché PWA para abrir la interfaz sin conexión.
- Diseño adaptable a móviles.

## Importante: antes de usar con clientes reales
Esta carpeta es un **starter funcional de interfaz**, no una plataforma de producción ya conectada. GitHub Pages solo aloja archivos estáticos. Para que los clientes creen cuentas compartidas desde cualquier teléfono y para que los pedidos y cambios se sincronicen entre dispositivos, configura un backend como Supabase.

El modo local de demostración guarda datos en el navegador/dispositivo actual. No es una base de datos compartida, no es seguro para producción y borrar datos del navegador puede eliminarlos.

### 1. Crear backend Supabase
1. Crea un proyecto en Supabase.
2. En Authentication habilita Email/Password y configura confirmación de correo según tus necesidades.
3. Crea las tablas y políticas usando `supabase/schema.sql`.
4. Copia Project URL y anon/public key.
5. En `app.js`, completa `CONFIG.supabaseUrl` y `CONFIG.supabaseAnonKey`.
6. Añade el correo del administrador a `CONFIG.adminEmails`.

**Nunca pongas la `service_role` key en `app.js`, GitHub ni en el navegador.** Solo se puede usar la anon/public key con políticas RLS correctas.

> La conexión de autenticación incluida es una base de partida. Para operación real, completa las funciones de lectura/escritura de productos y pedidos con las tablas del esquema y prueba las políticas con cuentas de cliente y administrador antes de abrir la tienda.

### 2. Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub, por ejemplo `nexo-pro-wge`.
2. Sube el contenido de esta carpeta a la raíz del repositorio (no subas la carpeta comprimida como único archivo).
3. Ve a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
5. Guarda y espera la URL `https://TU-USUARIO.github.io/nexo-pro-wge/`.

### 3. Instalar en Android / AppGeyser
Abre la URL publicada en Chrome Android y usa **Instalar aplicación** o **Añadir a pantalla principal**. Si utilizas AppGeyser como envoltorio web, coloca la URL HTTPS publicada. Comprueba su soporte para service workers/PWA: algunos envoltorios no ofrecen el mismo comportamiento que Chrome.

### 4. Yappy
El flujo actual registra el pedido como **Pendiente de confirmación** y permite al comercio confirmar manualmente el pago. No procesa cobros ni verifica automáticamente pagos Yappy. Para eso se necesita acceso oficial a la integración/servicio comercial de Yappy y credenciales del comercio; nunca recolectes PIN, contraseña ni códigos de Yappy dentro de esta web.

### 5. Offline
El service worker almacena los archivos de la aplicación y el navegador conserva los datos locales. En este starter, los cambios offline son locales al dispositivo. La sincronización segura multiusuario requiere backend y una cola de cambios que aún debe implementarse y probarse antes de producción.

## Seguridad
- Usa HTTPS.
- Activa RLS en todas las tablas.
- No confíes en precios o totales enviados por el navegador: recalcúlalos en servidor.
- Verifica stock y estado de pago en backend.
- Configura autorización de administrador en servidor; ocultar botones no es control de acceso.
- No guardes contraseñas en localStorage en una versión de producción.
- No incluyas categorías ni ventas de bienes sujetos a restricciones de edad o artículos peligrosos.
