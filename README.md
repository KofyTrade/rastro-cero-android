# Rastro Cero para Android

Aplicación local de privacidad para descubrir exposiciones públicas de tus datos personales y preparar solicitudes de eliminación. Esta es la versión **Android 1.0.1**.

## Descargar e instalar

1. Abre la [última release](../../releases/latest).
2. Descarga **RastroCero-Android-1.0.1.apk**.
3. Ábrelo en el móvil y, si Android lo pide, permite instalar apps desconocidas desde el navegador o gestor de archivos.
4. Instala encima de la versión anterior. Android conserva tus datos locales. Después, abre Rastro Cero.

Requiere **Android 10 o superior**. El APK ocupa unos 0,45 MB.

## Novedades de la 1.0.1

- **Teléfonos:** se corrige la búsqueda. Bing RSS devolvía páginas genéricas para los números y el filtro las descartaba. Con Bing, los teléfonos se omiten en la búsqueda automática y se avisa en la pantalla; la búsqueda manual de teléfonos se hace en **Yandex**, con un botón destacado en Búsquedas.
- La consulta manual de un teléfono ruso usa los **diez dígitos sin prefijo** (por ejemplo, 9161234567), para encontrar tanto páginas que muestran «+7» como «8».
- Si la búsqueda incluye nombre y teléfono, Bing busca el nombre y omite el teléfono, indicándolo en el resultado.
- Con **Brave** o **SerpApi** y una clave propia la búsqueda automática de teléfonos sigue disponible.

## Características

- Búsqueda web con **Bing** sin clave, región **Rusia** por defecto y filtro de resultados no relacionados.
- Búsqueda manual en Google, Bing, DuckDuckGo y **Yandex**, y directorio de 26 servicios.
- Fotos con búsqueda inversa asistida mediante la hoja de compartir de Android.
- Hallazgos, prioridades, solicitudes de eliminación y seguimiento.
- DeepSeek, Have I Been Pwned, Brave y SerpApi son opcionales y usan tus propias claves.
- Datos guardados dentro de la aplicación, sin cuentas ni sincronización. Las claves de API se cifran con **Android Keystore**. La app solo solicita el permiso de Internet.
- Exportación e importación de copia de seguridad JSON (sin claves). Las exportaciones se guardan en **Descargas/Rastro Cero**.

## ¿Por qué no hay búsqueda automática de teléfonos?

El RSS gratuito de Bing no interpreta bien los números: devuelve páginas sin relación que el filtro descarta para evitar falsos positivos. Yandex es mucho mejor para números rusos, pero bloquea las consultas automatizadas con captcha. Por eso la app te ofrece **Buscar en Yandex** en la búsqueda manual; los resultados que encuentres se registran con **Añadir hallazgo**. No es que no exista información: es una limitación de la fuente gratuita.

## Notas

- APK firmado para instalación directa fuera de Google Play, con una clave de depuración de Android para uso personal.
- Al ser una instalación directa, Android puede mostrar un aviso de seguridad; elige continuar solo si confías en el archivo.
- **SHA-256:** `0ff02cdc419af81bd15ba3d6af5ed8b6052302785bbd0e3e28307abb4451e7b2`

Rastro Cero no está afiliada a Incogni, DeepSeek, Microsoft, Google, Brave, SerpApi ni Have Been Pwned.
