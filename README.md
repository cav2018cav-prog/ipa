# Downeezer para iPhone (SwiftUI)

Proyecto nativo en **SwiftUI** de **Downeezer** con paleta púrpura estilo Deezer, búsqueda, Top/Charts automáticos, playlists, favoritos, vistas previas de 30 s (`AVPlayer`), descifrado Blowfish-CBC en Swift puro y guardado directo en la app **Archivos** del iPhone.

## Cómo generar el archivo `Downeezer.ipa` gratis (sin Mac)

1. Crea un repositorio **privado** en GitHub (por ejemplo `downeezer-ios`).
2. Descomprime `Downeezer-iOS.zip` y sube el contenido de la carpeta `Downeezer-iOS` (incluyendo la carpeta oculta `.github`) a la raíz de ese repositorio.
3. En GitHub, abre la pestaña **Actions** → selecciona **Compilar Downeezer iOS (.ipa)** → pulsa **Run workflow** (o espera a que se ejecute automáticamente tras subir los archivos).
4. En ~3 minutos verás el check verde. Entra a la ejecución y descarga el artefacto **`Downeezer-iOS-IPA`** (contiene `Downeezer.ipa`).

## Cómo instalar `Downeezer.ipa` en tu iPhone

- **Con Sideloadly (desde tu Windows):**
  1. Instala Sideloadly en tu PC con Windows.
  2. Conecta tu iPhone por cable USB.
  3. Arrastra `Downeezer.ipa` a Sideloadly, escribe tu Apple ID y pulsa **Start**.
  4. En el iPhone ve a **Ajustes → General → VPN y gestión de dispositivos** y confía en tu perfil de desarrollador.
- **Con AltStore / SideStore:** Abre `Downeezer.ipa` directamente en AltStore o SideStore para firmarlo e instalarlo.

## Dónde quedan tus canciones

Todas las pistas descargadas se guardan en:
**App Archivos → En mi iPhone → Downeezer**
