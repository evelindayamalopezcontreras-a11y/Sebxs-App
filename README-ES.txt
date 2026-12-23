SEBXS APP - PROYECTO ANDROID

Este proyecto crea una aplicación Android llamada "Sebxs App" que abre:
https://sebxsapp.base44.app/

La aplicación usa WebView, por lo que necesita conexión a Internet y muestra la web publicada de Base44. No copia ni convierte el código interno de Base44; funciona como una app contenedora.

CÓMO GENERAR EL APK GRATIS CON GITHUB ACTIONS
1. Crea un repositorio nuevo en GitHub (por ejemplo: Sebxs-App).
2. Sube TODO el contenido de esta carpeta al repositorio, conservando la carpeta .github.
3. Abre la pestaña Actions del repositorio.
4. Selecciona "Build Sebxs App APK" y pulsa "Run workflow" (o espera a que termine el primer push a main).
5. Cuando termine correctamente, abre la ejecución y descarga el artefacto "Sebxs-App-APK".
6. Dentro del ZIP descargado estará app-debug.apk. Pásalo a tu Android e instálalo. Android puede pedir permiso para instalar desde esa fuente.

También puedes abrir esta carpeta en Android Studio y compilar con Build > Build APK(s).

DATOS
Nombre: Sebxs App
Paquete: com.sebxs.app
Versión: 1.0
Página: https://sebxsapp.base44.app/

NOTAS
- Esta es una APK de depuración (debug), suficiente para instalar y probar; no está firmada como publicación de Play Store.
- La web debe seguir publicada y requiere Internet.
- El icono personalizado está incluido en las carpetas mipmap.
