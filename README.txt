REVISTAS UTEQ - DANNA
Código de la guía del ingeniero, páginas 17 a 54, unido por archivo.

FORMA RECOMENDADA (aprovecha tu proyecto ya creado con SDK 37):
1. Cierra Android Studio y guarda una copia de tu proyecto original.
2. En tu proyecto original reemplaza la carpeta app/src/main COMPLETA por app/src/main de este ZIP. No mezcles carpetas: así evitas MainActivity y temas duplicados.
3. Reemplaza app/build.gradle.kts por el de este ZIP. Conserva los archivos Gradle de la raíz, el wrapper y el catálogo de versiones de TU proyecto. Si la raíz usa alias para el plugin Android, es compatible con id("com.android.application") siempre que lo declare con apply false; si no, conserva el bloque plugins original con alias(libs.plugins.android.application).
4. Abre tu proyecto original en Android Studio y sincroniza Gradle. Selecciona un emulador API 37 y ejecuta app.

FORMA ALTERNATIVA (proyecto separado):
Abre esta carpeta en Android Studio. Se incluye configuración de raíz AGP 9.2.0 con Kotlin integrado. No se incluye el binario del wrapper Gradle; utiliza una distribución Gradle compatible instalada (o copia el wrapper de tu proyecto original y conserva su versión AGP de raíz si corresponde). SDK 37 y conexión a Internet necesarios.

Estructura: 13 archivos Kotlin en ec.edu.uteq.revistas, 4 layouts XML, styles.xml y AndroidManifest.xml. Se conservan Volley, Glide, RecyclerView, AppCompat y Material con versiones del PDF. Solo se adapta Gradle al SDK 37 y al plugin moderno con Kotlin integrado.

Verificación: XML analizados y referencias locales de recursos revisadas. No se ejecutó una compilación Android ni se comprobó la disponibilidad de la API en vivo. El código de descarga del PDF conserva la carpeta externa privada de la aplicación indicada en la guía.
