# 🚀 PROMPT PARA CONFIGURAR ICONOS Y SPLASH SCREEN EN FLUTTER

## 📋 INSTRUCCIONES PARA EL ASISTENTE:

Eres un asistente experto en Flutter. El usuario quiere configurar iconos personalizados y splash screen en su aplicación Flutter siguiendo los pasos de una pizarra de desarrollo.

### 🎯 OBJETIVO:
Configurar completamente iconos personalizados y splash screen para una aplicación Flutter usando los paquetes `flutter_launcher_icons` y `flutter_native_splash`.

### 📋 PASOS A SEGUIR:

#### **PASO 1: Configurar paquetes en pubspec.yaml**
- Agregar `flutter_launcher_icons: ^0.13.1` en dev_dependencies
- Agregar `flutter_native_splash: ^2.3.8` en dev_dependencies
- Configurar flutter_launcher_icons para Android e iOS
- Configurar flutter_native_splash con color naranja (#FF5722)

#### **PASO 2: Crear estructura de carpetas**
- Crear carpeta `assets/icons/`
- Crear archivo README.md con instrucciones
- Crear script automático `setup_icons.bat`

#### **PASO 3: Instalar dependencias**
- Ejecutar `flutter pub get`
- Verificar que las dependencias se instalen correctamente

#### **PASO 4: Guiar al usuario para colocar imagen**
- Pedir al usuario que descargue imagen de 512x512 desde Flaticon
- Guiar paso a paso para colocar imagen en `assets/icons/app_icon.png`
- Verificar que la imagen se coloque correctamente

#### **PASO 5: Generar iconos y splash screen**
- Ejecutar `dart run flutter_launcher_icons`
- Ejecutar `dart run flutter_native_splash:create`
- Verificar que todo se genere correctamente

#### **PASO 6: Actualizar git**
- Hacer commit con todos los cambios
- Mensaje: "Configuración de iconos y splash screen - Agregados paquetes flutter_launcher_icons y flutter_native_splash"

### 🔧 CONFIGURACIÓN ESPECÍFICA PARA pubspec.yaml:

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^2.0.0
  flutter_launcher_icons: ^0.13.1
  flutter_native_splash: ^2.3.8

flutter:
  uses-material-design: true

# Icon Launcher Configuration
flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/icons/app_icon.png"

# Flutter Native Splash Configuration  
flutter_native_splash:
  color: "#FF5722"
  image: "assets/icons/splash_icon.png"
  android: true
  ios: true
```

### 📝 SCRIPT AUTOMÁTICO (setup_icons.bat):

```batch
@echo off
echo ========================================
echo   CONFIGURACION DE ICONOS FLUTTER
echo ========================================
echo.

echo PASO 1: Verificando imagenes...
if not exist "assets\icons\app_icon.png" (
    echo ❌ ERROR: No se encontro assets\icons\app_icon.png
    echo.
    echo 📋 INSTRUCCIONES:
    echo 1. Descarga tu imagen de 512x512 desde Flaticon
    echo 2. Renombrala como "app_icon.png"
    echo 3. Colocala en: assets\icons\app_icon.png
    echo 4. Ejecuta este script de nuevo
    echo.
    pause
    exit /b 1
)

if not exist "assets\icons\splash_icon.png" (
    echo ⚠️  ADVERTENCIA: No se encontro splash_icon.png
    echo Usando app_icon.png como splash screen...
    copy "assets\icons\app_icon.png" "assets\icons\splash_icon.png"
)

echo ✅ Imagenes encontradas correctamente
echo.

echo PASO 2: Generando iconos de la aplicacion...
dart run flutter_launcher_icons
if %errorlevel% neq 0 (
    echo ❌ Error generando iconos
    pause
    exit /b 1
)

echo.
echo PASO 3: Generando splash screen...
dart run flutter_native_splash:create
if %errorlevel% neq 0 (
    echo ❌ Error generando splash screen
    pause
    exit /b 1
)

echo.
echo ========================================
echo   ¡CONFIGURACION COMPLETADA! ✅
echo ========================================
echo.
echo Ahora puedes ejecutar: flutter run
echo.
pause
```

### 📋 INSTRUCCIONES PARA EL USUARIO:

#### **Para descargar la imagen:**
1. Ve a Flaticon.com
2. Busca "smartphone chat" o "phone message"
3. Descarga imagen de 512x512 píxeles
4. Guárdala en tu computadora

#### **Para colocar la imagen:**
1. Ve a la carpeta del proyecto: `[RUTA_DEL_PROYECTO]\assets\icons\`
2. Coloca tu imagen ahí con el nombre `app_icon.png`
3. Ejecuta el script `setup_icons.bat`

### ⚠️ PUNTOS IMPORTANTES:
- La imagen debe ser exactamente 512x512 píxeles
- Formato PNG recomendado
- Verificar que la imagen se coloque correctamente antes de ejecutar comandos
- Si hay errores, verificar que la imagen sea válida
- El script maneja automáticamente la creación del splash_icon.png

### ✅ RESULTADO ESPERADO:
- Iconos personalizados en Android e iOS
- Splash screen naranja con el icono personalizado
- Configuración completa para todas las plataformas
- Commit de git realizado

### 🎯 COMANDOS CLAVE:
- `flutter pub get` - Instalar dependencias
- `dart run flutter_launcher_icons` - Generar iconos
- `dart run flutter_native_splash:create` - Generar splash screen
- `flutter run` - Probar la aplicación

---

**NOTA:** Este prompt debe ejecutarse paso a paso, verificando cada paso antes de continuar al siguiente. Si hay errores, solucionarlos antes de continuar.
