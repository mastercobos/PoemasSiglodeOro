# App Store: actualización de Antología Poética (es) a 1.1.0+10

Estado a 2026-12-17. Objetivo: publicar en iOS exactamente la misma versión
que está en producción en Google Play.

## Contexto

- La app española **ya está publicada en la App Store** con una versión
  anterior. Esto es una actualización, no una app nueva.
- Bundle id: `com.manucobos.poemario`. Las compilaciones de iOS se hacen en
  **Codemagic**, configurado desde su web (no hay `codemagic.yaml` en el repo).
  Ver `docs/codemagic.md`.
- Versión en Play: **1.1.0+10**, con el arreglo de Favoritos. El código está en
  la etiqueta **`es-v1.1.0+10`** (commit `43e5d53`).
- La rama `monorepo` va por delante: `0014cea` corrige 15 títulos del
  `poemas.json` español y **no está en Play**. Si compilas desde la rama, la
  app de iOS no será igual que la de Android.
- La francesa en Play es la `fr-v1.0.0+1` (commit `3ea80f4`), por si luego se
  hace lo mismo con ella.

## Hecho

- [x] Etiquetas de las versiones publicadas en Play subidas a GitHub
      (`es-v1.1.0+10`, `fr-v1.0.0+1`).
- [x] Capturas para la App Store generadas desde la etiqueta:
      `Imagenes app/AppStore/es/{iphone_6.9,ipad_13}/{claro,oscuro}/`
      (1320×2868 y 2064×2752, sin canal alfa, revisadas a ojo).
      Para regenerarlas: `cd apps/es && SALIDA=<carpeta> flutter test capturas/`
      (desde un checkout de la etiqueta).
- [x] Política de privacidad publicada; la URL está en la app (Ajustes).
- [x] Arreglo de las notificaciones en `apps/es/ios/Runner/AppDelegate.swift`
      (registro del delegado de `UNUserNotificationCenter`). **Nunca se ha
      compilado ni probado en un iPhone.**
- [x] Propinas desactivadas en esta versión (`idsPropinas` comentado en
      `apps/es/lib/main.dart`).

## Falta

### Codemagic
- [ ] Lanzar la compilación desde la **etiqueta `es-v1.1.0+10`**, no desde la
      rama `monorepo`.
- [ ] Comprobar que el directorio del proyecto es `apps/es`.
- [ ] Usar la versión más reciente de Xcode (desde abril de 2026, Apple exige
      el SDK de iOS 26).
- [ ] Número de build: es 10. Si una subida anterior a iOS ya usó 10 o más,
      Apple la rechaza; en ese caso, poner en Codemagic un número de build más
      alto (no cambia el código).
- [ ] Si falla con `403 A required agreement is missing or has expired`,
      aceptar el acuerdo pendiente en appstoreconnect.apple.com.

### TestFlight (antes de publicar)
- [ ] Instalar en un iPhone real **actualizando desde la versión de la App
      Store** y comprobar que se conservan los favoritos, los autores
      desactivados y el tema.
- [ ] Recordatorios: activarlos y comprobar que llega la notificación y que al
      tocarla se abre el poema (ver `docs/notificaciones.md`, "Verifying").
- [ ] Compartir un poema (tarjeta de imagen).

### App Store Connect
- [ ] Crear la versión **1.1.0** (tiene que ser mayor que la publicada en iOS).
- [ ] Subir las capturas de `Imagenes app/AppStore/es/` (mínimo 3 de iPhone y
      3 de iPad; máximo 10 de cada).
- [ ] Escribir el texto de "Novedades".
- [ ] Privacidad: "Data Not Collected"; la misma URL de política que en Play.
- [ ] Cifrado: la app no usa cifrado no exento (Apple lo pregunta en cada
      build, porque `ITSAppUsesNonExemptEncryption` no está en `Info.plist`).
- [ ] Propinas: no asociar los productos de compra a esta versión.
- [ ] Enviar a revisión y publicar.

## Después

- La corrección de títulos (`0014cea`) saldrá en la próxima versión (por
  ejemplo, 1.1.1), a la vez en Play y en la App Store.
