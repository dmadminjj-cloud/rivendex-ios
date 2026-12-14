Rivendex 2.4 para iOS (com.rivendex.amigos)
==========================================

Este paquete incluye www/index.html con la pestana Jugando ya reparada
y los ganchos nativos de Capacitor (@capacitor/filesystem y @capacitor/share).

Opcion 1: Generar el archivo Rivendex.ipa con GitHub Actions (sin Mac)
1. Crea un repositorio en GitHub y sube todo el contenido de este ZIP
   (incluida la carpeta oculta .github/workflows/ios-ipa.yml).
2. Entra en Actions -> "Build Rivendex iOS IPA (sin firmar)" -> Run workflow.
3. Descarga el artefacto Rivendex-ipa (contiene Rivendex.ipa).
4. Firmalo e instalalo en tu iPhone o iPad con Sideloadly o AltStore.

Opcion 2: Compilar localmente en un Mac con Xcode
1. Ejecuta: npm install && npm run ios:init && npm run ios:open
2. En Xcode selecciona tu Team en Signing & Capabilities y pulsa Run o Archive.

Opcion 3: Instalar como app de pantalla de inicio sin firma (Safari)
1. Publica la carpeta www/ por HTTPS (por ejemplo en GitHub Pages).
2. Abrela en Safari en iPhone/iPad y pulsa Compartir -> Anadir a pantalla de inicio.
