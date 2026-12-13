# Perfiles PWSR para impresoras Anycubic Photon

Biblioteca de **257 perfiles de resina (.pwsr)** para el laminador **Anycubic Photon Workshop**. Cada archivo corresponde a una combinación de impresora y resina, con los parámetros de impresión que recomienda el fabricante.

**[⬇ Descargar todos los perfiles (ZIP)](https://github.com/Expertos3D/perfiles-pwsr-anycubic/releases/latest/download/perfiles-pwsr-anycubic-photon.zip)**

Guía completa en español: [Archivo PWSR en Photon Workshop: qué es y cómo importarlo](https://expertos3d.com/software-3d/archivo-pwsr-photon-workshop)

## Qué es un archivo PWSR

Es un perfil de resina de Photon Workshop. No es un modelo ni un archivo de impresión: no se copia al USB de la impresora. Lo usa el laminador para aplicar de una vez los parámetros de exposición y de movimiento de la plataforma.

Cada perfil incluye:

| Parámetro en Photon Workshop | Qué controla |
|---|---|
| Layer Thickness | Grosor de capa |
| Normal Exposure Time | Exposición de las capas normales |
| Bottom Exposure Time | Exposición de las capas base |
| Bottom Layers | Número de capas base |
| Off Time | Pausa con la luz apagada entre capas |
| Z Lift Distance | Altura de elevación de la plataforma |
| Z Lift Speed / Z Retract Speed | Velocidad de subida y de bajada |
| Anti-Aliasing | Suavizado de los bordes |

## Cómo importarlo

1. Abre Photon Workshop y entra en **Printer Configuration Manage**.
2. Elige tu impresora (si no aparece, añádela con **Add Printer**).
3. En **Resin-Printing Settings**, pulsa **Import Resin** y selecciona el archivo .pwsr.
4. Revisa los valores y haz una prueba de exposición antes de una impresión larga.

Los nombres de los menús cambian un poco entre versiones del programa.

## Impresoras incluidas

Photon Mono M7 Pro · M7 (modo estándar y modo rápido) · M7 Max (velocidad estándar y alta) · Mono M5 · M5s · M5s Pro · Mono 4 · Mono 4 Ultra · Mono 4K · Mono 2 · Mono · Mono SQ · Mono X · Mono X2 · Mono X 6K · Mono X 6Ks · Photon M3 · M3 Plus · M3 Max · M3 Premium · Photon D2 · Photon Ultra · Photon S.

**No hay perfiles para Photon P1 ni P1 Max.**

La lista completa de combinaciones y valores está en [`manifest.csv`](manifest.csv).

## Límites que conviene conocer

- Los parámetros de impresión proceden de la tabla oficial de ajustes de resina de Anycubic. El propio fabricante la presenta como datos de referencia de laboratorio, válidos con la potencia de luz de fábrica.
- Los datos internos de la resina (curva de penetración de la luz, densidad, precio, volumen) proceden de una plantilla. **No son una calibración del fabricante** para cada resina. Precio y volumen no afectan a la impresión.
- En la Photon Mono M7 Max el fabricante no indica el grosor de capa; los perfiles usan 0,05 mm.
- Por debajo de 20 °C, Anycubic recomienda aumentar la exposición un 30 % y reducir la velocidad del eje Z un 30 %.
- Un perfil es un punto de partida. El resultado depende de la impresora, del estado de la lámina FEP/ACF, del lote de la resina y de la temperatura. Haz siempre una prueba de exposición.
- Los nombres de las resinas se mantienen tal como aparecen en la tabla del fabricante.

## Origen

Biblioteca adaptada a partir de la publicada por el equipo de [3DSN](https://3dsn.ru/novosti/tpost/pwsr-anycubic-photon-workshop), con la documentación traducida y revisada por EXPERTOS3D.

EXPERTOS3D no está afiliado a Anycubic. Anycubic y Photon Workshop son marcas de sus respectivos propietarios. Los archivos se ofrecen tal cual, sin garantía.

---

**English:** 257 resin profiles (.pwsr) for Anycubic Photon Workshop, one per printer and resin, with Anycubic's published print settings. Import via Printer Configuration Manage → Resin-Printing Settings → Import Resin. Internal resin data comes from a template and is not factory calibration. Always run an exposure test.

Equipo EXPERTOS3D · [expertos3d.com](https://expertos3d.com) · info@expertos3d.com
