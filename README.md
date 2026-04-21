PRIMER DEBER
Capturas de la actividad

<img width="510" height="1048" alt="image" src="https://github.com/user-attachments/assets/efa402de-f85b-4036-a644-1e4936d24b22" />

<img width="508" height="1046" alt="image" src="https://github.com/user-attachments/assets/6858bf9d-f9f0-470d-a562-1e22c6335450" />

<img width="492" height="996" alt="image" src="https://github.com/user-attachments/assets/368816f5-b8dd-4cf2-b5d4-df5d42a7e695" />

<img width="502" height="80" alt="image" src="https://github.com/user-attachments/assets/27dc6100-85e9-4811-8a16-198ebef07a1a" />

Ya que la galería del celular NO respeta necesariamente el nombre del archivo pero se puede visualizar el nombre atravez de un explorador de archivos como google files .
<img width="915" height="292" alt="image" src="https://github.com/user-attachments/assets/1a077556-1dc2-4b8c-a43a-2b9f745d6907" />

<img width="329" height="758" alt="image" src="https://github.com/user-attachments/assets/7ed71cc8-f8c7-4e5e-912c-3ad656232b01" />

 SEGUNDO DEBER

# 📸 Photo Gallery App

Aplicación móvil desarrollada con **Ionic + Capacitor** que permite capturar, guardar y visualizar imágenes en el dispositivo móvil.

---

## 🚀 Descripción

**Photo Gallery** es una aplicación que permite al usuario:

* Capturar fotos usando la cámara del dispositivo 📷
* Guardar imágenes en el almacenamiento interno 📁
* Visualizar las imágenes dentro de la aplicación 🖼️
* Identificar los archivos guardados con un nombre personalizado

---

## 🛠️ Tecnologías utilizadas

* Ionic Framework
* Angular
* Capacitor
* Android Studio
* TypeScript
* HTML / SCSS

---

## 📱 Funcionalidades principales

### 📷 Captura de imágenes

Uso del plugin de cámara para tomar fotografías desde el dispositivo.

### 💾 Almacenamiento

Las imágenes se guardan en el dispositivo utilizando el plugin Filesystem.

```ts
const fileName = `Montaluisa_${Date.now()}.jpeg`;
```

✔ Cumple con el requisito de incluir el apellido en el nombre del archivo.

---

### 🖼️ Visualización

Las imágenes se muestran dentro de la app usando rutas convertidas:

```ts
Capacitor.convertFileSrc(savedFile.uri)
```

---

## 🎨 Diseño de la aplicación

### 🧩 Icono de la aplicación

Se creó un icono personalizado utilizando:

```bash
npx capacitor-assets generate
```

Ubicación del archivo:

```
resources/icon.png
```

---

### 🌅 Splash Screen

Se diseñó un splash screen personalizado con las siguientes características:

* Resolución: **2732 x 2732 px**
* Logo centrado
* Fondo claro

⚠️ Nota importante:
Debido a restricciones de Android 12+, el splash nativo solo muestra un icono.
Por esta razón, el diseño completo del splash se implementó dentro de la aplicación.

---

## ⚙️ Configuración Android

Se realizaron configuraciones manuales en Android Studio:

### 📄 styles.xml

```xml
<style name="AppTheme.NoActionBarLaunch" parent="Theme.SplashScreen">
    <item name="android:windowSplashScreenBackground">#FFFFFF</item>
    <item name="android:windowSplashScreenAnimatedIcon">@drawable/splash</item>
</style>
```

---

### 📄 strings.xml

```xml
<resources>
    <string name="app_name">Photo Gallery</string>
    <string name="title_activity_main">Photo Gallery</string>
</resources>
```

---

### 📄 file_paths.xml

```xml
<paths xmlns:android="http://schemas.android.com/apk/res/android">
    <external-path name="external_files" path="."/>
    <files-path name="files" path="."/>
    <cache-path name="cache" path="."/>
</paths>
```

---

## 🧪 Ejecución del proyecto

### ▶️ Ejecutar en Android

```bash
ionic build
npx cap sync
npx cap open android
```

---

### 📲 Ejecutar en dispositivo físico

1. Activar **Depuración USB**
2. Conectar el celular
3. Ejecutar desde Android Studio

---

## ⚠️ Problemas encontrados y soluciones

| Problema                    | Solución                               |
| --------------------------- | -------------------------------------- |
| Android no reconocía el SDK | Configuración manual del SDK           |
| Error `adb not found`       | Configurar variables de entorno        |
| Dispositivo `offline`       | Reconectar y autorizar USB             |
| Splash no se mostraba       | Configuración manual en styles.xml     |
| Recursos faltantes          | Crear `strings.xml` y `file_paths.xml` |

---

## 📂 Estructura del proyecto

```
photo-gallery/
│
├── src/
├── resources/
│   ├── icon.png
│   └── splash.png
│
├── android/
│   └── app/src/main/res/
│
└── package.json
```

---

## 👨‍💻 Autor

**Diego Montaluisa**

---

## 📌 Conclusión

Durante el desarrollo de esta aplicación se aprendió a:

* Integrar Ionic con Android Studio
* Manejar almacenamiento de archivos
* Configurar recursos nativos de Android
* Solucionar errores comunes de compilación
* Adaptarse a cambios en Android (como el Splash Screen)
---
