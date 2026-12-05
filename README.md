# Car App

**Prototipo Android de tablero vehicular con mapas, audio local y viajes simulados.**

[English](README.en.md) · [Descargar demo](https://github.com/HeyAlexx/car-app-showcase/releases/tag/v0.3-demo) · [Decisiones técnicas](TECHNICAL_OVERVIEW.md) · [Validación](VALIDATION.md)

![Inicio: vehículo y audio a la izquierda, mapa a la derecha](assets/home.png)

Car App explora cómo una tablet Android puede reunir el mapa, funciones multimedia y una vista del vehículo en una interfaz legible. La versión 0.3 es un prototipo funcional para evaluación: las funciones de mapa y audio son reales, mientras que los instrumentos y los viajes usan datos simulados.

Este repositorio es una **presentación de portafolio**. Incluye documentación y capturas; la aplicación se ofrece como APK de demostración en Releases. **El código fuente de la aplicación no se publica.** El nombre Car App es provisional.

## Qué se puede probar

- Mapa interactivo de OpenStreetMap en Inicio, Viaje y Autonomía, con zoom, búsqueda y un marcador de carro.
- Inicio con vehículo y audio a la izquierda; mapa a la derecha, aproximadamente 55 % del área principal.
- Ubicación del dispositivo con permiso contextual y seguimiento solo mientras la app está visible.
- Reproductor de audio local, selector de archivos y una melodía de prueba incluida.
- Velocímetro y tacómetro RPM, viaje persistente y calculadora de autonomía de **demostración**.
- Navegación con iconos, reloj, estado de internet, tema nocturno y accesos rápidos.

Las búsquedas por nombre dependen del geocodificador de Android; también se pueden usar coordenadas. Las indicaciones de ruta se abren en una aplicación externa.

## Galería

| Tablero de instrumentos | Viaje con mapa |
|---|---|
| ![Velocidad y RPM simuladas](assets/dashboard.png) | ![Viaje simulado y mapa](assets/trip.png) |

| Audio local | Tema nocturno |
|---|---|
| ![Reproductor local](assets/music.png) | ![Ajustes y tema nocturno](assets/night.png) |

## Estado y límites

| Disponible en el prototipo | Pendiente |
|---|---|
| Mapas en línea y selección de destino | Navegación giro a giro integrada y mapas offline |
| Audio local y permisos de ubicación | Integración con el radio, Spotify o Android Auto |
| Instrumentos y viajes simulados | Lecturas OBD, consumo y autonomía reales |
| Pruebas en emuladores Android 15 | Tablet física e instalación en un vehículo |

No sustituye los instrumentos del vehículo. Evalúa la interfaz con el carro estacionado. El mapa necesita internet y la vista inicial es una demostración en San José, no una ubicación real del usuario.

## Probar el APK

1. Abre la [última release](https://github.com/HeyAlexx/car-app-showcase/releases/tag/v0.3-demo) y descarga **CarApp-0.3-demo.apk**. Android mínimo declarado: 8.0 / API 26; las pruebas documentadas se realizaron en Android 15.
2. En un emulador, arrastra el APK a su pantalla. En un dispositivo Android, abre el archivo y autoriza esa fuente de instalación si se solicita.
3. Abre **Car App · Demo**. El simulador está habilitado y detenido: ajusta la velocidad y pulsa Iniciar simulación.
4. Prueba el mapa, el tablero y el audio incluido. El botón de ubicación solicita el permiso solo al utilizarlo.

El APK está firmado con una clave de depuración para pruebas. No es una publicación de Play Store. Las descargas automáticas de «Source code» de GitHub contienen solamente este repositorio de presentación, **no las fuentes Android**.

## Decisiones y evidencia técnica

Kotlin · Jetpack Compose · Android LocationManager y Geocoder · MediaPlayer · WebView con Leaflet · JUnit · Android Lint.

Ocho pruebas unitarias aprobadas y comprobaciones funcionales de mapas, búsqueda, instrumentos, audio y tema nocturno en emulador. La recepción GPS se comprobó con coordenadas sintéticas en un AVD con GPS habilitado. [Detalles y límites de validación](VALIDATION.md).

## Contexto del proyecto

Proyecto personal de [Alexander / HeyAlexx](https://github.com/HeyAlexx), iniciado a partir de una necesidad de interfaz para tablet en un Hyundai Tucson 2011. El perfil de vehículo se mantiene separado de los componentes de mapa, audio y cálculos para permitir futuras adaptaciones.

El trabajo incluye definición de requisitos, dirección de las iteraciones de interfaz, integración y validación del prototipo, con **desarrollo asistido por IA mediante Codex**. No se presenta como implementación manual exclusiva ni como producto terminado.

[Privacidad y permisos](PRIVACY.md) · [Créditos y licencias de terceros](THIRD_PARTY_NOTICES.md)

