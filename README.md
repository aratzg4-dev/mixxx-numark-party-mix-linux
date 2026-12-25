# Mixxx Numark Party Mix II — Mapeos y configuración en Linux

Mapeos MIDI de código abierto, guías de configuración y scripts de optimización para usar la controladora DJ **Numark Party Mix II** en **Linux** con **Mixxx**.

## Por qué existe este proyecto
Muchas controladoras DJ económicas no cuentan con soporte oficial para Linux ni con documentación de mapeo actualizada. Este repositorio busca ofrecer configuraciones listas para usar, soluciones para la retroiluminación LED y guías de enrutamiento de audio para la comunidad DJ de código abierto.

## Características
- **Mapeo MIDI personalizado (`.midi.xml`)** adaptado para Mixxx.
- **Guía de configuración de audio** para obtener baja latencia con PipeWire / ALSA.
- **Notas de calibración de LEDs y Jog Wheels** en kernels Linux.
- **Guía de instalación paso a paso** en español e inglés.

## Inicio rápido
1. Conecta tu Numark Party Mix II por USB.
2. Clona o descarga este repositorio:
   `git clone https://github.com/aratzg4-dev/mixxx-numark-party-mix-linux.git`
3. Copia los archivos de mapeo a tu carpeta de controladoras de Mixxx:
   `cp mappings/* ~/.mixxx/controllers/`
4. Abre **Mixxx** → **Preferencias** → **Controladores**, selecciona la Numark Party Mix II y carga el mapeo.

## Hoja de ruta (Roadmap)
- [x] Estructura inicial del repositorio y guía de configuración
- [ ] Mapeo MIDI XML completo para cambio a 4 decks y botones FX
- [ ] Script instalador automatizado en bash
- [ ] Perfiles de latencia para PipeWire

## Contribuciones
¡Las contribuciones, reportes de errores y *pull requests* son bienvenidos!

## Licencia
Distribuido bajo la Licencia MIT. Consulta el archivo `LICENSE` para más información.
