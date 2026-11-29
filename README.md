# SIS-Biomec Móvil — Sistema de Gestión y Rendimiento Deportivo (SGRD)

Aplicación móvil desarrollada en **React Native + Expo (SDK 54)** como versión móvil del sistema SIS-Biomec para el **Club Piscinas Bolivarianas**. Permite al personal técnico y entrenadores gestionar atletas, sesiones de entrenamiento, asistencia, marcas y tiempos, observaciones técnicas y perfiles de usuario desde el teléfono.

## Módulos principales

| Módulo | Descripción |
|---|---|
| Login / Registro | Autenticación con usuarios semilla, captcha y validación de credenciales |
| Inicio | Dashboard con estadísticas del estado global (atletas, sesiones, observaciones) |
| Atletas | Registro, edición, eliminación y búsqueda de atletas (formulario por pasos) |
| Sesiones | Planificación y completado de sesiones de entrenamiento |
| Asistencia | Registro de asistencia por atleta y escaneo de token QR |
| Marcas y Tiempos | Registro de marcas con filtros y formularios por prueba/estilo |
| Cronómetro en vivo | Cronómetro con parciales por tramo |
| Observaciones Técnicas | Observaciones por atleta con calificación 1-5 |
| Mi Perfil | Consulta y edición del perfil del usuario conectado |

Además: menú lateral (Drawer), tema claro/oscuro y navegación programática con paso de parámetros.

## Usuarios de prueba

| Usuario | Contraseña | Rol |
|---|---|---|
| entrenador | entrenador123 | Entrenador Principal |
| maria | maria12345 | Asistente Técnico |
| atleta | atleta123 | Atleta Federado |

## Datos del proyecto

- **Universidad:** Universidad Politécnica Territorial Andrés Eloy Blanco
- **Materia:** Electiva III
- **Profesor:** José Escalona

### Integrantes

- José Miguel Pirolo
- José Antonio Pirolo
- Verónica Villamizar
- Jesús Regalado

## Requisitos previos

- **Node.js 18+** y npm (https://nodejs.org)
- App **Expo Go** instalada en el teléfono (Android) para probar escaneando el QR
- (Opcional) Emulador Android para probar en PC

## Librerías necesarias

| Librería | Versión | Uso |
|---|---|---|
| expo | ~54.0.37 | Framework de desarrollo (SDK 54) |
| react / react-native | 19.1.0 / 0.81.5 | Núcleo de la interfaz móvil |
| @react-navigation/native | ^7.1.17 | Navegación principal |
| @react-navigation/native-stack | ^7.3.26 | Navegación de pila (formularios y pantallas) |
| @react-navigation/drawer | ^7.6.4 | Menú lateral SGRD |
| react-native-screens | ~4.16.0 | Optimización nativa de pantallas de navegación |
| react-native-gesture-handler | ~2.28.0 | Gestos para el drawer |
| react-native-safe-area-context | ~5.6.0 | Respeto de márgenes seguros del dispositivo |
| react-native-reanimated | ~4.1.1 | Animaciones fluidas |
| redux / react-redux | 5.0.0 / ^9.2.0 | Estado global |
| @reduxjs/toolkit | ^2.9.0 | Slices, store y acciones (datos simulados) |
| react-hook-form | ^7.64.0 | Formularios con validación |
| @expo/vector-icons | ^15.0.3 | Íconos (FontAwesome) |
| expo-linear-gradient | ~15.0.8 | Degradados en botones y acentos |
| expo-font / expo-status-bar | ~14.0.12 / ~3.0.9 | Fuentes y barra de estado |

Todas se instalan automáticamente con el comando de instalación (ver abajo).

## Instalación y ejecución

```bash
# 1. Clonar el repositorio
git clone https://github.com/jesustorrealba18/SISBIOMEC-MOVIL.git
cd SISBIOMEC-MOVIL

# 2. Instalar las dependencias
npm install

# 3. Iniciar el servidor de desarrollo
npx expo start
```

Luego escanear el **QR** que aparece en la terminal con la app **Expo Go** (Android), o presionar `a` para abrir en un emulador.

### Generar el APK (opcional)

```bash
npx eas-cli build --platform android --profile preview
```

Requiere cuenta gratuita en https://expo.dev. El perfil `preview` (ver `eas.json`) genera un `.apk` instalable directamente en el teléfono.

## Estructura del proyecto

```
SISBIOMEC-MOVIL/
├── App.js                  → Providers (Redux, tema, SafeArea) y navegación
├── index.js                → Punto de entrada Expo
├── app.json                → Configuración de la app (nombre, iconos, paquete Android)
├── eas.json                → Perfiles de compilación EAS (preview → APK)
├── package.json            → Dependencias
└── src/
    ├── components/         → Componentes reutilizables (formularios, tarjetas, filtros, etc.)
    ├── config/             → Tema, menú, catálogos y usuarios semilla
    ├── context/            → ThemeContext (claro/oscuro)
    ├── hooks/              → Custom hooks (auth, atletas, sesiones, marcas, cronómetro, etc.)
    ├── routes/             → AppNavigator (Drawer + Stack)
    ├── store/              → Redux Toolkit (index + slices por módulo)
    ├── utils/              → Fechas, tiempos, validaciones y seguridad
    └── views/              → Pantallas de la aplicación
```

## Notas

- Los datos son ficticios y viven en memoria (Redux Toolkit); no hay backend ni base de datos real.
- Proyecto desarrollado originalmente en Expo Snack y exportado para compilación con EAS Build.
