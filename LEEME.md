# Kit Android para Delirium (arm64)

1. Crea un repo nuevo en GitHub y sube TODO el contenido de esta carpeta (incluida `.github`).
2. En el repo: pestaña Actions > "Build Delirium for Android" > Run workflow.
3. Cuando termine (puede tardar 20-40 min), baja el artifact `libdelirium_godot-android-arm64`
   y descomprímelo: es `libdelirium_godot.so`.
4. En tu proyecto de Godot:
   - pon el `.so` en `addons/delirium/`
   - reemplaza `addons/delirium/delirium.gdextension` y `demo/main.gd` por los de `project-changes/`
   - copia `project-changes/demo/android_boot.gd` a `demo/`
   - si exportas APK: en el preset de Android > Resources > "Filters to export non-resource files"
     agrega `*.xrt, *.txt`.
5. Abre el proyecto en Godot para Android y dale Play.

El parche (`patches/godot-binding.patch`) son los 2 cambios que describía tu PORTAR.md,
rehechos sobre el fork upstream. NO se compiló ni probó aquí.
