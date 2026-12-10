# Pitch CORPTUR · Destino Turístico Inteligente

Presentación interactiva (scrollytelling) para el Señor Alcalde de Manaure Balcón del Cesar:
el Sistema de Información Turístico de CORPTUR, su red de tótems NFC y los datos vivos de oferentes.

## Cómo verla

El gemelo 3D necesita servirse por http (abierta con doble clic muestra la versión 2D).

```powershell
python -m http.server 5180
```

Luego abrir <http://localhost:5180>. También funciona publicada en GitHub Pages.

## Contenido

- `index.html`: página completa (CSS y JS en el mismo archivo).
- `media/`: fotos, videos y audio de Manaure, y referencias de tótems NFC.
- `vendor/`: GSAP, ScrollTrigger, Lenis y Three.js locales (funciona sin CDN).

Datos en vivo desde la hoja de Google Sheets de oferentes (pestañas Oferentes, ProductosOfrecidos y Aves),
con respaldo local si no hay conexión.
