# Registro INE 1.1 — CBTis 83

Prototipo Android 9 o posterior. No necesita Android Studio para construirlo mediante GitHub Actions.

## Compilar en GitHub
1. Crear un repositorio privado vacío en GitHub. No subir datos reales ni fotografías.
2. Extraer este ZIP. Subir el contenido de la carpeta del proyecto a la raíz del repositorio, incluyendo `.github/workflows/build.yml` (la carpeta oculta es indispensable). Si el cargador web no incluye esa carpeta, crear el archivo desde Add file > Create new file con esa ruta y pegar su contenido.
3. Abrir Actions > Construir APK Android > Run workflow. Si Actions está deshabilitado, habilitarlo primero. También se ejecuta al subir a main o master.
4. Cuando termine correctamente, abrir la ejecución y descargar el artefacto RegistroINE-APK. Extraer app-debug.apk e instalarlo en Android autorizando temporalmente la instalación desde esa fuente.
5. La APK es de pruebas, firmada con clave debug. No usarla como distribución institucional definitiva. Una nueva compilación puede tener otra clave y no permitir actualizar la instalación anterior.

## Funciones y pruebas
Captura frontal de resolución completa mediante cámara externa, reducción a máximo 2400 píxeles para OCR, importación, ML Kit local, revisión manual, registro de entrada y salida, SQLite, exportación ZIP con Registro.xlsx y Fotografias. El selector Android permite elegir un proveedor de nube si está instalado. Extraer el ZIP completo antes de abrir Excel en computadora. Probar con datos ficticios: captura, OCR, edición, entrada, salida, exportación y apertura del vínculo.

No se ha compilado ni probado en Android. No incluye PIN, cifrado adicional, búsqueda predictiva, restauración de respaldos ni sincronización automática. ZIP sin cifrar. No utilizar credenciales reales hasta implementar controles de acceso, cifrado, retención y aviso de privacidad institucional. No se verifica autenticidad del INE. No recopilar datos innecesarios.
