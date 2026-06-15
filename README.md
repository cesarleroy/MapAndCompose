# Mapa y Compose 📅
Aplicación Android desarrollada con **Jetpack Compose** para la Unidad 8 del curso.

## Características
* **Interoperabilidad con AndroidView**: Integración de un `CalendarView` clásico de Android dentro del árbol de composición usando `AndroidView`, demostrando cómo reutilizar Views tradicionales en Compose.
* **Estado reactivo desde una View clásica**: El listener `setOnDateChangeListener` del `CalendarView` actualiza un `mutableStateOf` en Compose, propagando el cambio a todos los composables que dependen de ese estado.
* **Animación de resultado**: La tarjeta con la fecha seleccionada aparece con una combinación de `fadeIn` y `slideInVertically`, dando retroalimentación visual al usuario.
* **Lógica de estado adicional**: Además de mostrar la fecha formateada, se calcula cuántos días faltan para el fin de semana más próximo con base en el día seleccionado.
* **UI con Material 3**: Superficie con esquinas redondeadas, colores de acento semitransparente y soporte para Dynamic Color en Android 12+.

## 📄 Archivos principales
* [MainActivity.kt](./app/src/main/java/com/example/mapcompose/MainActivity.kt) — Punto de entrada, configura el tema y monta la pantalla principal
* [CalendarScreen.kt](app/src/main/java/com/example/mapcompose/ui/screens/CalendarScreen.kt) — Composable principal con el `AndroidView` y la lógica de estado
* [Theme.kt](app/src/main/java/com/example/mapcompose/ui/theme/Theme.kt) — Configuración de colores y `MaterialTheme` con soporte claro/oscuro

## 📄 Aplicación
La aplicación completa (ya compilada) se encuentra en el siguiente archivo:
* [APK](./assets/map-and-compose.apk)

## 📸 Vista Previa
> ![Preview](./assets/map-and-compose_preview.gif)

## 🛠️ Tecnologías
* Kotlin
* Jetpack Compose (AndroidView, mutableStateOf, AnimatedVisibility)
* CalendarView (Android SDK — View clásico)
* Material Design 3

---
*Programación de Dispositivos Móviles 5CV51*

*Carmona González César Leroy - IPN UPIICSA*
