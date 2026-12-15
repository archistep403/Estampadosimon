# Estampados Simón — prototipo Full Stack

## Inicio en Windows
1. Iniciar Docker Desktop.
2. Abrir terminal en esta carpeta y ejecutar `docker compose up --build`.
3. Abrir http://localhost:5173. API: http://localhost:8080/api/productos.
4. Administrador local: admin@duoc.cl / 1234. Cambiar ADMIN_PASSWORD antes del primer inicio. No publicar estas credenciales.
5. En Android Studio abrir la carpeta android, sincronizar Gradle (JDK 17, SDK 35, Gradle 8.9) y ejecutar en emulador. Si falta Gradle wrapper, generar con una instalación de Gradle 8.9: `gradle wrapper --gradle-version 8.9`. Para dispositivo físico cambiar BASE por la IP LAN del PC y permitir puerto 8080.

## Alcance y limitaciones
El catálogo original no estuvo accesible en la consulta pública: no se inventaron productos ni precios. Crear productos en Admin, indicando categoría y URLs de imágenes autorizadas separadas por comas. La web ofrece las 16 regiones y una selección parcial de comunas; Android permite escribir ambas. No hay validación de dígito verificador del RUT, pago electrónico, envío de correo ni carrito múltiple: se registran pedidos unitarios y contactos en MySQL. Administración disponible en web. No se ejecutó compilación completa ni prueba con Docker o Android SDK en el entorno de creación. Prototipo local: antes de producción configurar HTTPS, secretos persistentes, CORS restringido, validaciones y pruebas. La clave JWT aleatoria invalida sesiones al reiniciar salvo que se configure JWT_SECRET.

## API
GET /api/productos; POST /api/registro, /api/login, /api/contacto, /api/pedidos; GET /api/admin; POST /api/productos; PUT y DELETE /api/productos/{id}. Operaciones privadas requieren Authorization: Bearer TOKEN.

## Actualización v2
Catálogo importado del SQL original: solo categorías, productos habilitados y nombres de imágenes; no se importan clientes ni credenciales. 16 regiones y 346 comunas en /api/regiones. Carrito múltiple y estados de pedidos. Se usa una tabla pedidos_v2 nueva; los pedidos antiguos no se migran. Para una instalación limpia usar un volumen nuevo (no borrar datos existentes sin respaldo).

Copiar .env.example a .env y configurar SMTP_USER (cuenta Gmail remitente) y SMTP_PASSWORD (contraseña de aplicación de Google). El destinatario está fijado en archistep403@gmail.com. Si falla SMTP, el mensaje queda guardado y la interfaz informa el fallo.

Imágenes: el SQL contiene nombres, no archivos. No se pudo verificar la ruta pública del sitio. Configurar IMAGE_BASE_URL con la URL real de la carpeta de imágenes, incluyendo la barra final. Si se deja vacío no se muestran imágenes importadas. Los nombres se conservan en MySQL. No se han descargado imágenes.

Ejecutar docker compose up --build. No se verificó compilación Docker ni Android en este entorno.
La carga inicial usa INSERT IGNORE al arrancar: no sobrescribe productos existentes, pero vuelve a insertar productos originales eliminados. Para evitarlo, retirar data.sql tras la primera carga.


## Imagenes locales (V3)
Las 566 imagenes referenciadas se incluyen en api/src/main/resources/static/imagenes. No se necesita IMAGE_BASE_URL; dejarla vacia. La API devuelve URLs absolutas segun el host de la solicitud, incluido 10.0.2.2 para el emulador Android. Reconstruir con docker compose up -d --build. No borrar el volumen MySQL.

## SMTP V4
El archivo .env local ya configura Gmail. No compartir ni subir a Git. Si la clave fue revocada, reemplazar SMTP_PASSWORD. Ejecutar docker compose up -d --build. Envio real no probado.

## V5: teléfono y documentos
Teléfono obligatorio en checkout web y Android. Boleta o factura interna (sin validez tributaria), precios considerados IVA incluido. Descarga PDF en Mis compras y Admin web; Android permite elegir documento, descarga desde web. Pedidos anteriores no tienen documento ni teléfono. Nueva tabla compatible con volumen existente. Copiar .env.example a .env y configurar SMTP con una nueva contraseña de aplicación; no se distribuyen secretos.

V6: estado Cancelado disponible en administración y API. Los pedidos cancelados se conservan y se excluyen del total no cancelado. No se repone stock ni se realizan reembolsos automáticamente.

## V7 - Identidad visual
Logo y favicon en web/public. Icono Android en res/mipmap-* y logo en drawable-nodpi. Recompilar la APK para ver el nuevo icono.

## V8
Tema claro/oscuro persistente en web y Android. Menú móvil desplegable en web y navegación desplazable en Android.
