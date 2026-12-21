# Rastro Cero para Android

Aplicación local de privacidad para descubrir rastros públicos de tus datos y preparar solicitudes de eliminación. Esta es la versión **Android 1.1.1**.

## Descargar e instalar

1. Abre la [última release](../../releases/latest).
2. Descarga **RastroCero-Android-1.1.1.apk**.
3. Ábrelo en el móvil y, si Android lo pide, permite instalar apps desconocidas desde el navegador o gestor de archivos.
4. Instala encima de la versión anterior: tus datos locales se conservan.

Requiere **Android 10 o superior**. El APK ocupa unos 0,44 MB y es gratis; no tiene compras ni funciones bloqueadas.

## Pantalla única: Buscar tu rastro

Al abrir la app aparece un solo formulario:

- **Nombre**
- **Correo**
- **Teléfono**
- **Tu foto**

Pulsa **Guardar y buscar gratis**. La app guarda todo en el móvil y busca lo que se puede ver gratis en Internet. No hay que configurar claves ni un asistente de fuentes de pago.

En Android la navegación queda reducida a **Buscar gratis**, **Hallazgos**, **Eliminación** y **Ajustes**.

> **Novedad 1.1.1:** si el perfil venía de una versión anterior con Brave o SerpApi seleccionados sin clave, la app vuelve automáticamente a Bing y evita el aviso que pedía una clave de Brave.

## Qué se puede buscar gratis y qué no

- **Nombre y correo:** búsqueda web con Bing. Algunos resultados pueden ser pocos porque Bing gratuito indexa solo una parte de la web.
- **Teléfono:** Bing RSS no interpreta bien los números. Tras guardar, pulsa **Buscar en Yandex · recomendado**. Se abre Yandex con los diez dígitos rusos sin prefijo (por ejemplo, 9161234567), sin comillas, para intentar cubrir tanto «+7» como «8». Revisa los resultados y regístralos en Hallazgos.
- **Foto:** se guarda una copia reducida y, al pulsar **Buscar mi foto**, se abre la hoja de compartir de Android para elegir Google Lens, Yandex, TinEye u otra app.
- **Cuentas y suscripciones antiguas:** la web no permite listar cuentas privadas. La app ofrece botones para abrir búsquedas en Gmail, Yandex Mail, Mail.ru y Outlook con términos como «подтверждение регистрации», «добро пожаловать», «отписаться» o «unsubscribe». Rastro Cero no lee tu correo ni pide contraseñas.
- **No es una búsqueda de toda Internet:** millones de registros están en bases de datos privadas y no son visibles para ningún buscador web. La app no accede a bases filtradas ni a la dark web.

## Privacidad

- Los datos se guardan dentro de la aplicación en el móvil, sin cuentas ni sincronización.
- La app solo solicita el permiso de **Internet**.
- Las copias de seguridad JSON no incluyen claves. En Android se exportan e importan desde **Ajustes → Tus datos**.
- La versión Android no muestra fuentes opcionales con clave; todo lo que aparece en su interfaz es gratuito.

## Notas

- APK firmado para instalación directa fuera de Google Play, con una clave de depuración de Android para uso personal.
- Al ser una instalación directa, Android puede mostrar un aviso de seguridad; elige continuar solo si confías en el archivo.
- **SHA-256:** `3be626ace81b9fbc87720425224eb2ce7972619f2c7d15f6eba80fe669f99323`

Rastro Cero no está afiliada a Incogni, DeepSeek, Microsoft, Google, Brave, SerpApi ni Have Been Pwned.

