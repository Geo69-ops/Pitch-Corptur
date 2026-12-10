# Pitch CORPTUR · Destino Turístico Inteligente

Presentación interactiva (scrollytelling) para el Señor Alcalde de Manaure Balcón del Cesar:
el Sistema de Información Turístico de CORPTUR, su red de tótems NFC y los datos vivos de oferentes.

En línea: <https://geo69-ops.github.io/Pitch-Corptur/>

## Presentar

- Botones abajo a la derecha: anterior, siguiente, descargar y pantalla completa.
- Teclado o control remoto de presentaciones: → / Av Pág / Espacio avanza, ← / Re Pág retrocede,
  Inicio y Fin saltan al principio o al final, F activa pantalla completa.

## Sin Internet

1. Descargar el paquete: botón de descarga de la presentación, o
   <https://github.com/Geo69-ops/Pitch-Corptur/archive/refs/heads/main.zip>.
2. Descomprimir.
3. Abrir `index.html` con doble clic en Chrome o Edge.

Todo va incluido: fotos, videos, cantos, tipografías y el gemelo 3D. Sin conexión se muestran los datos
guardados de la hoja; con conexión se sincroniza sola.

## Contenido

- `index.html`: página completa (CSS y JS en el mismo archivo).
- `media/`: fotos, videos y audio de Manaure, y referencias de tótems NFC.
- `vendor/`: GSAP, ScrollTrigger, Lenis y Three.js locales. `three.classic.min.js` es la misma
  versión de Three.js empaquetada para abrir el archivo con doble clic.
- `fonts/`: Plus Jakarta Sans y JetBrains Mono (licencia SIL OFL).

Datos en vivo desde la hoja de Google Sheets de oferentes (pestañas Oferentes, ProductosOfrecidos y Aves),
con respaldo local si no hay conexión.
