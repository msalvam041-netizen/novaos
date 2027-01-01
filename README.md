# NovaOS: un móvil en 3D dentro del navegador

Simulación de un teléfono en 3D hecha con Three.js. Tiene pantalla de inicio, apps, linterna, ajustes y un asistente de chat. Funciona en el navegador, sin instalar nada.

**Probarlo:** https://msalvam041-netizen.github.io/novaos/

## Qué incluye

- **Brinco:** el juego de ritmo, incluido dentro del móvil. Tiene el mismo nivel secreto que la versión independiente. Ver [Brinco-Game](https://github.com/msalvam041-netizen/Brinco-Game).
- **Asistente:** una app de chat. Responde con reglas sencillas (por ejemplo, cálculos o algunas órdenes como "enciende la linterna"). Si lo activas en *Ajustes*, las preguntas abiertas van a una IA local con Ollama.
- **Linterna:** se enciende desde el panel rápido, que se abre deslizando desde arriba. Con la luz encendida, pulsa *Ver el flash* para girar el móvil y ver el haz.
- **Ajustes:** tema, fondo, brillo y la configuración de la IA local.

## Usar la IA local (Ollama)

La IA es opcional y viene desactivada. Para usarla necesitas Ollama en tu ordenador:

1. Instala [Ollama](https://ollama.com) y descarga un modelo pequeño, por ejemplo `ollama pull llama3.2`.
2. Arranca Ollama permitiendo esta web:
   ```bash
   OLLAMA_ORIGINS="https://msalvam041-netizen.github.io" ollama serve
   ```
   Si lo ejecutas en local con `python3 -m http.server`, usa también `http://127.0.0.1:8000` en `OLLAMA_ORIGINS`.
3. En el móvil, ve a **Ajustes → IA local (Ollama)** y actívala.

Tus mensajes no salen de tu ordenador cuando usas Ollama. Si alguien escribe algo relacionado con hacerse daño, la app no lo envía a la IA y muestra los teléfonos 024 y 112.

## Ejecutarlo en local

Descarga `index.html` y, desde su carpeta:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Después abre http://127.0.0.1:8000/ en el navegador.

## Créditos

- Three.js, biblioteca 3D (licencia MIT).
- Brinco se inspira en **Geometry Dash**, de RobTop Games; no tiene relación oficial con esa obra.
- Tipografía Fredoka (Google Fonts, licencia OFL).
