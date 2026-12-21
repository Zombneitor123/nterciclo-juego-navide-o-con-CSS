# 🎄 Operación Navidad — Rescate en el Campus Davante | MEDAC

Videojuego interactivo de temática navideña ambientado en el **Campus Davante MEDAC**, desarrollado **100 % con HTML5 y CSS3 (sin JavaScript)** para la práctica **Interciclo: juego navideño con CSS** de la asignatura de *Lenguaje de Marcas* (1º DAM).

---

## 🚀 Cómo ejecutar el proyecto

No requiere compilación, dependencias externas ni servidor obligatorio:

1. Clona este repositorio o descárgalo en ZIP:
   ```bash
   git clone https://github.com/Zombneitor123/nterciclo-juego-navide-o-con-CSS.git
   ```
2. Abre la carpeta del proyecto.
3. Haz doble clic sobre **`index.html`** para abrirlo en cualquier navegador moderno (**Chrome, Edge, Firefox o Safari**).
4. *(Opcional)* También puedes servirlo localmente con Live Server en VS Code o ejecutando `python -m http.server 8000` y abriendo `http://localhost:8000`.

---

## 🎮 Cómo se juega

El trineo de Papá Noel sufrió un fallo al sobrevolar el **Campus Davante MEDAC** y dejó caer **12 regalos mágicos** por todo el recinto.

### Reglas y objetivos
1. **Configura tu partida** en la pantalla inicial:
   - **Dificultad:** `Relajado` (55 s · movimiento suave), `Campus` (40 s · estándar) o `Leyenda DAM` (28 s · turbo).
   - **Ayudante navideño:** `🎅 Santa Dev`, `🦌 Reno CSS` o `🧝 Elfo MEDAC`.
2. Pulsa **¡Empezar Misión!** para comenzar la cuenta atrás.
3. **Atrapa los 12 regalos** haciendo clic sobre ellos antes de que se vacíe la barra de tiempo:
   - 🎁 **Regalos normales** (`Regalo DAM`, `Café Recreo`, `Bola Campus`, `Galleta`, `Calcetín CSS`, `Bastón`): **+100 pts**
   - 💻 **Regalos especiales** (`Portátil`, `Gorro Santa`, `Teclado RGB`, `Campana`): **+150 pts**
   - ⭐ **Regalos dorados** (`Estrella MEDAC`, `Diploma 10`): **+200 pts** *(puntuación máxima perfecta: 1600 pts)*
4. **Esquiva los 3 bugs del Grinch** (`👾 Bug 404`, `🪨 Carbón` y `💀 Error CSS`):
   - Cada bug resta **-100 puntos** y **1 vida** (empiezas con 3 corazones ❤❤❤).
   - Si tocas los 3 bugs pierdes todas las vidas y aparece la pantalla de derrota del Grinch.
5. **Controles adicionales:**
   - **⏸ Pausar / Reanudar:** detiene todas las animaciones y el cronómetro en cualquier momento.
   - **❓ Cómo jugar:** abre el panel de instrucciones (implementado con el atributo nativo `popover`).
   - **↺ Menú / Jugar otra partida:** reinicia completamente el estado y el temporizador mediante `<button type="reset">`.

### Condiciones de fin de partida
- **🏆 Victoria:** atrapar los 12 regalos antes de que se acabe el tiempo. El cronómetro se detiene y recibes el **Diploma Navideño Davante | MEDAC** con tu puntuación final.
- **⏰ Derrota por tiempo:** la barra de tiempo llega a 0 antes de recoger los 12 regalos.
- **👾 Derrota por vidas:** perder los 3 corazones tocando los 3 bugs navideños.

---

## 🎨 Protagonismo del CSS y arquitectura técnica

Todo el juego —diseño, escenario, animaciones, puntuación y estados— está construido únicamente con **HTML5 semántico y CSS3 moderno**:

- **Maquetación con CSS Grid y Flexbox:** estructura principal en Grid (`header`, `main`, `footer`), HUD responsive en Grid, botones, pastillas de selección y guirnalda en Flexbox.
- **Animaciones con `@keyframes` y `transition`:**
  - 15 trayectorias diferentes para regalos y trampas (`transform: translate3d(...)`) aceleradas por GPU.
  - Cuenta atrás (`countdown-drain`), nieve en dos capas con paralaje (`snowfall`), vuelo del trineo (`sleigh-flight`), estrellas (`twinkle`) y guirnalda navideña (`garland-glow`).
  - Transiciones suaves en hover, corazones, bandejas de colección, bolas del árbol de Navidad y overlays.
- **Lógica 100 % CSS (0 líneas de JavaScript):**
  - Selector relacional `:has()` junto a `<input type="radio">` y `<input type="checkbox">` para gestionar pantallas, dificultad, avatar, pausa, derrota y victoria.
  - **CSS Counters** (`counter-reset` / `counter-increment`, incluyendo valores negativos `-100`) para calcular puntos y regalos en tiempo real.
  - **Variables CSS (`:root`)** y capas **`@layer`** (`reset`, `tokens`, `base`, `layout`, `scene`, `gameplay`, `overlays`, `motion`).
- **Accesibilidad:** landmarks semánticos, enlace de salto, foco `:focus-visible`, botón de pausa (`animation-play-state: paused`) y soporte para `@media (prefers-reduced-motion: reduce)`.

---

## 📁 Estructura del repositorio

```text
.
├── index.html   # Estructura semántica HTML5, controles de estado y popover nativo
├── styles.css   # Diseño Davante MEDAC, escenario navideño en CSS y animaciones
├── README.md    # Documentación del proyecto
└── .gitignore   # Exclusiones básicas del entorno
```

---

## Uso de IA

Para el desarrollo de este proyecto se utilizó **Antigravity (asistente de IA basado en Gemini)** como herramienta de apoyo en las siguientes tareas:

- **Consultas de sintaxis y conceptos avanzados de CSS3:** resolución de dudas sobre el funcionamiento de `:has()`, orden del DOM necesario para `counter-reset` / `counter-increment` con incrementos negativos, organización con `@layer` y uso del atributo nativo `popover` de HTML5.
- **Diseño y estructura del código:** apoyo en la estructuración de las animaciones `@keyframes`, el escenario navideño en CSS puro y el ajuste de accesibilidad (`prefers-reduced-motion`, foco visible y pausa de animaciones).
- **Revisión y depuración:** comprobación en navegador del correcto funcionamiento de los contadores CSS, la detención del cronómetro al ganar y la ausencia de errores en consola (como la adición de un favicon SVG embebido).
