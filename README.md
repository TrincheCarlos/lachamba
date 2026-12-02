# La Chamba 🎮 — By Trinche Carlos

El videojuego de **la Charlon**, el personaje de los sketches de [Trinche Carlos](https://www.youtube.com/@trinchecarlos).

- **Cacha flojos:** tómales foto a los flojos de la oficina antes de que se escondan.
- **¡Corre, Charlon!:** corre a cumplir las órdenes del jefe saltando todo lo que te estorba.
- **¡Pelea!:** enfréntate uno contra uno a El Dormilón, El del Cel, El Tortero y más.

## Jugar
- **En el navegador:** la página de GitHub Pages de este repositorio (carpeta `docs`).
- **App de Android:** en la sección **Releases** → `LaChamba.apk`.

## Cómo está armado
- `docs/` → el juego (una sola página `index.html` + letras). GitHub Pages lo publica.
- `android/` → la app de Android (Capacitor). GitHub Actions la compila sola en cada cambio
  (`.github/workflows/fabricar-apk.yml`) y publica el APK en Releases.
