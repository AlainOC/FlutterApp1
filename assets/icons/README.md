# Instrucciones para los Iconos

## Archivos necesarios:

1. **app_icon.png** - Imagen de 512x512 píxeles para el icono de la aplicación
   - Debe ser PNG con fondo transparente
   - Reemplaza el archivo placeholder actual

2. **splash_icon.png** - Imagen para el splash screen (pantalla de carga)
   - Puede ser la misma imagen que app_icon.png o una versión más grande
   - Debe ser PNG

## Cómo reemplazar las imágenes:

1. Descarga tu imagen de 512x512 desde Flaticon
2. Renómbrala como `app_icon.png`
3. Cópiala a esta carpeta: `assets/icons/`
4. Para el splash screen, puedes usar la misma imagen o crear una versión específica
5. Renómbrala como `splash_icon.png` y cópiala a la misma carpeta

## Una vez que tengas las imágenes:

Ejecuta estos comandos en la terminal:
```
flutter pub run flutter_launcher_icons:main
dart run flutter_native_splash:create
```
