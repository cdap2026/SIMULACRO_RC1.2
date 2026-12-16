# Simulacro RC1.1 — Android APK

Proyecto Android que empaqueta una copia autónoma de la web indicada: https://cdap2026.github.io/SIMULACRO_RC1.1/ . La versión descargada se conserva como `index.html` en la raíz y como asset de Android. Se retiraron únicamente los scripts inyectados de telemetría/desafío de Cloudflare; la aplicación se ejecuta localmente, sin conexión a internet.

## APK automático en GitHub

1. Sube todo el contenido de esta carpeta a la raíz de un repositorio GitHub.
2. Abre **Actions**. El workflow **Build APK - Simulacro RC1.1** compila al hacer push o con **Run workflow**.
3. Descarga el artifact `simulacro-ciencias-rc1-1-debug-apk`.

Es un APK `debug` para pruebas e instalación controlada. Para distribución, crea una versión release firmada y pruébala en el modelo Android de destino.

## Compilación local

Abre esta carpeta en Android Studio con JDK 17, Android SDK Platform 35 y Build Tools 35.0.0. Genera con **Build > Build Bundle(s) / APK(s) > Build APK(s)**. El archivo debug se crea en `app/build/outputs/apk/debug/app-debug.apk`.

La app guarda los datos en el almacenamiento local del WebView. No incluye lector de tarjetas ni sincronización de respuestas entre dispositivos. El contenido incluido es una instantánea del sitio en la fecha de empaquetado; cambios futuros en GitHub Pages no se actualizarán automáticamente dentro del APK.
