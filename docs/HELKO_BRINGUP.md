# Helko — primera etapa con SapoChat Tiny / Hermes Gadget

Se trabaja exclusivamente en la rama `helko/spotpear-bringup`; no se modifica `main`.

## Dispositivo conocido

- SpotPear ESP32-S3 1.28 BOX (revisión ESP32-S3 v0.2), flash 16 MB, PSRAM 8 MB.
- Pantalla circular GC9A01 240 × 240, con SPI, inversión y retroiluminación activa en bajo.
- Códec ES8311 (micrófono y altavoz) por verificar físicamente con este firmware.
- Batería y botón BOOT GPIO0.
- El firmware anterior Helko v0.2 mostró `CST816D: no detectado ID=00`; **no hay prueba de que este ejemplar tenga sensor táctil**.
- Copia de seguridad original completa en el ordenador del propietario; **no subirla a GitHub**.

## Alcance de este paso

Este primer trabajo no modifica la lógica de audio ni la interfaz. Usa el perfil del repositorio `spotpear-box128` y añade una compilación aislada en GitHub Actions. Solo una compilación completada sin errores justifica descargar el artefacto; **el paso en CI no demuestra funcionamiento físico**.

No instalar la imagen hasta inspeccionar su empaquetado, las particiones, los offsets de flash y los cambios respecto al respaldo. La ruta de regreso es restaurar la imagen original completa de 16 MB después de verificar su SHA-256.

## Comprobaciones después de instalar

1. Arranque y colores correctos, sin imagen invertida.
2. Activación del botón BOOT y navegación alternativa si no hay tacto.
3. Diagnóstico del I2C del panel táctil antes de afirmar que existe.
4. Micrófono y altavoz ES8311 sin ruido ni sobrecalentamiento.
5. Batería y carga; mantener la alimentación por USB durante las primeras pruebas.
6. Configuración de Wi-Fi sin publicar contraseñas.
7. Enlace y autorización con un servidor Hermes propio. El dispositivo **no tiene IA autónoma sin ese servidor**.

## Herramientas

La compilación usa GitHub Actions; no requiere reinstalar el SDK en macOS.

Fuente original: [SapoChat Tiny](https://github.com/sapochat/tiny), derivado de [Hermes Gadget](https://github.com/Adolanium/hermes-gadget-sdk); conservar licencias y atribuciones existentes.
