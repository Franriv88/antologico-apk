# Antológico — APK (React Native + Expo)

Aplicación móvil nativa para **usuarios finales** de la plataforma Antológico.  
Permite descubrir talleres, reservar cupos y gestionar reservas.

## Stack

| Capa | Tecnología |
|---|---|
| Framework | React Native + Expo SDK 58 |
| Build | EAS Build (profile: `preview`) |
| Auth | Firebase Auth (Google Sign-In) |
| Backend | Firebase SQL Connect (Data Connect) + Cloud Functions |
| Navegación | React Navigation 7 |

## Instalación

1. Descargar el archivo `.apk` desde la sección **Releases** de este repositorio.
2. En el dispositivo Android, habilitar **Instalar desde fuentes desconocidas**.
3. Abrir el `.apk` descargado e instalar.

## Pantallas principales

- **Login** — Google Sign-In
- **Inicio** — Explorar talleres publicados de todos los espacios
- **Espacio** — Vista pública de un espacio con sus talleres y branding
- **Booking** — Detalle del taller + reserva de cupo
- **Mis Reservas** — Historial y estado de reservas del usuario
- **Perfil** — Datos de cuenta y cierre de sesión
- **QR Scanner** — Escaneo de códigos QR para acceso rápido a espacios

## Versión actual

- **v2.0** — React Native + Expo SDK 58
- Build ID: `1b1793f9-8f6f-4fbf-ada1-15e2210f8e54`
- Target: Android (API 35)

## Repositorio principal

El código fuente se encuentra en el monorepo principal:  
`apps/mobile-usuario/` dentro del repo privado de Antológico.
