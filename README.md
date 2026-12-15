<div align="center">

# ⚙️ ClockGears Engine

**Motor de videojuegos 2D — Gratuito, nativo en C++ y sin regalías.**

[![Última versión](https://img.shields.io/github/v/release/krisztsa/ClockGears-Engine?include_prereleases&label=Versión&color=d97706)](https://github.com/krisztsa/ClockGears-Engine/releases)
[![Descargas](https://img.shields.io/github/downloads/krisztsa/ClockGears-Engine/total?label=Descargas&color=b45309)](https://github.com/krisztsa/ClockGears-Engine/releases)
[![Precio](https://img.shields.io/badge/Precio-100%25%20Gratuito-16a34a)](https://github.com/krisztsa/ClockGears-Engine/releases)
[![Base](https://img.shields.io/badge/Base-C%2B%2B%20%2F%20Godot%20Fork-478cbf)](https://godotengine.org)
[![Meta 1.0](https://img.shields.io/badge/Meta%201.0-v1.0--2D--Master%20(Arco%202)-ea580c)](#-la-meta-v10-2d-master)
[![Progreso](https://img.shields.io/badge/Progreso-Fase%2012%20%2F%2050-c2410c)](#-hoja-de-ruta)
[![YouTube](https://img.shields.io/badge/YouTube-@KrisZtS-dc2626?logo=youtube&logoColor=white)](https://www.youtube.com/@KrisZtS)

<br>

[📥 Descargar](#-descarga) • [🎯 Propósito y v1.0](#-por-qué-existe-clockgears-engine) • [✨ Qué incluye](#-qué-incluye) • [🗺️ Hoja de Ruta](#-hoja-de-ruta) • [🛠️ Compilar](#️-cómo-compilar) • [📜 Licencia](#-licencia)

</div>

---

> [!WARNING]
> **AVISO SOBRE GRATUIDAD Y ESTAFAS:** ClockGears Engine es **completamente gratuito**. Se creó para que cualquiera pueda desarrollar videojuegos RPG sin pagar licencias ni suscripciones. Solo existe una opción voluntaria de donaciones fuera del programa. **Si alguien te cobró por este motor, has sido estafado.** La única vía oficial de descarga es este repositorio de GitHub.

## 📖 ¿Qué es ClockGears Engine?

**ClockGears Engine** es un motor de videojuegos **2D multi-género** construido en **C++** modificando directamente el código fuente de Godot Engine. Combina la inmediatez de un editor visual moderno con el rendimiento nativo de un motor profesional, pensado para que puedas diseñar, probar y publicar un videojuego completo **sin programar sistemas desde cero y sin pagar licencias ni regalías**.

Aunque nació con bases sólidas para RPG y Action RPG, **ClockGears Engine ya no es solo un motor para RPG**: está evolucionando hacia el **motor 2D definitivo** (antes de dar el salto al 2.5D/3D en versiones futuras), capaz de abarcar desde aventuras cenitales, *roguelikes*, juegos de gestión/granja y recolección por clic, hasta plataformas, *metroidvanias*, cacería de jefes complejos o combates con esquive —tanto en pixel art estricto como con gráficos 2D en alta definición— todo integrado en un único programa para **Windows y Android**.

- **Estado actual (`Beta 0.6.0` — Fase 12 Completa):** Completamente funcional para crear, probar (`F5`) y exportar juegos de principio a fin en Windows (`.exe`) y Android (`.apk`) con su formato nativo (`.cge` / `.cgs`), editor de mecanismos (`.cge_mec`), eventos avanzados, físicas 2D multi-género y su propio editor móvil (`CGE Android`).

---

## ✅ Ya Disponible en `Beta 0.6.0` (Fase 12 Completa)

La **`Beta 0.6.0`** rompe el límite clásico de los editores por cuadrícula y consolida las bases del motor 2D multi-género **100 % sin código**:

### ⚙️ 1. Sistema de Mecanismos (`.cge_mec`)
Un editor dedicado dentro del motor para crear entidades complejas, multi-tile y reutilizables (como calderas, trampas, cofres animados, estructuras interactivas o jefes) sin escribir una sola línea de código:
- **Composición por Piezas y Catálogo de Nodos:** Ventana modal con buscador instantáneo y categorías (*Visuales y Arte*, *Físicas y Colisiones*, *Iluminación y Efectos*, *Interfaz en el Mundo*, *Audio y Tiempo*, *Cámara y Utilidades*) con anidación padre/hijo.
- **Apartado de Animaciones Integrado:** Creación y gestión de clips (`Loop`, `Auto-reproducir`, `FPS`), reproductor en vivo, editor de tiras de fotogramas y pistas de *keyframes* de propiedades.
- **Lógica Visual Híbrida (Sin Código):** Estados, disparadores claros (`Al crear`, `Cada frame`, `Al interactuar`, `Área`, `Cronómetro`) y hoja de 2 columnas (`SI` | `HACER`) con variables propias y modificadores `Invertir (!)` y `Una sola vez (1x)`.
- **Integración en Eventos:** Pestaña **`Mecanismos`** con vista previa real y acceso a sus **Variables Propias editables** por instancia.

### 🖱️ 2. Eventos Avanzados e Interacción Directa
- **Activación por Clic, Toque y Puntero:** Disparadores `Al hacer clic / toque` y `Al mantener clic / toque`, control de rango por tiles, resaltado al pasar el puntero (`Hover`), coordenadas del cursor en tiempo real y comando `Mirar hacia el puntero`.
- **Fábrica de Eventos Pro:** Ramas anidadas (`Si / Si no / Fin Si`), bucles (`Repetir / Romper Bucle`), etiquetas y saltos, comentarios, copiar/pegar bloques completos (`Ctrl+C` / `Ctrl+V`), búsqueda rápida en el catálogo y búsqueda interna (`Ctrl+F`).
- **Eventos Animados y Posicionamiento Libre:** Spritesheets animados independientes por página, arrastre directo de eventos en el mapa, colocación píxel a píxel sin cuadrícula y operadores completos (`>=`, `==`, `!=`, `<=`, `>`, `<`) en condiciones de variable.
- **Seguidores del Grupo y Cámara Avanzada:** Miembros del grupo siguiendo al líder con sus sprites y animaciones reales (`Cambiar Seguidores`, `Reunir Seguidores`), además de paneo suave (`Scroll`), zoom interpolado y bloqueo de cámara compatible con `Camera Shake`.

### 🗺️ 3. Mapas y Físicas Multi-Género (2D)
- **Cenital y Vista Lateral en un mismo proyecto:** Soporte nativo por mapa para aventuras *top-down* o **plataformas / *metroidvania*** con gravedad, salto variable, doble salto, salto en pared (*wall jump*), *coyote time*, *jump buffer* y transiciones fluidas entre salas.
- **Herramientas de Mapeo y UI:** Autotiles **A1–A4** con cálculo automático de bordes y agua animada, regiones (`ID 0–255`), capas base y personalizadas unificadas con visibilidad, opacidad real al 100 % por defecto y bloqueo, además de **Exportación de Mapa a PNG**.

---

## 🚧 En Estado de Implementación: Fase 13

Actualmente comenzamos el desarrollo activo de la **Fase 13 (Inventario, Crafteo, Cultivos, Economía y Tiempo)** rumbo a la `v1.0-2D-Master`:

- **⏰ Tiempo, Calendario y Clima Dinámico:** Reloj configurable, ciclo de día y noche por mapa, calendario, estaciones del año y clima dinámico (`Despejado`, `Lluvia`, `Tormenta`, `Nieve`, `Niebla`) con comandos y condiciones de evento.
- **🎒 Inventario Avanzado y Economía:** Gestión por peso/ranuras, monedas múltiples, bancos/cofres de almacenamiento y editor visual de tiendas con stock y precios dinámicos.
- **⚒️ Crafteo y Recetas:** Sistema de fabricación por recetas, calidades de resultado y estaciones de trabajo.
- **🌱 Terreno y Agricultura:** Arado, siembra por estación, riego, crecimiento día a día, herramientas con energía/resistencia y recolección directa.

---

## 🎯 ¿Por qué existe ClockGears Engine?

Ante todo, **ClockGears Engine es una herramienta hecha por y para mí (Kris'ZtS)**. Nace de una necesidad real y muy concreta como desarrollador independiente: construir **mi motor definitivo y principal** para dar vida a todos mis futuros videojuegos bajo ClockGears Studio, agilizando al máximo la producción sin depender de licencias abusivas, suscripciones mensuales ni herramientas ajenas que te obligan a trabajar a contracorriente. En lugar de perder meses reprogramando desde cero un sistema de mapas, eventos, inventarios, combates o interfaces cada vez que nace una nueva idea, este proyecto concentra todo ese esfuerzo en una única base hecha a medida de mi propio flujo de trabajo.

Quien haya intentado crear un RPG o ARPG 2D en pixel art sin programar un motor desde cero conoce de sobra el muro con el que siempre se choca. Durante años, el estándar del mercado ha obligado a los creadores a elegir entre dos extremos frustrantes: o pasar meses escribiendo código para mover un personaje por una pantalla, o conformarse con herramientas tradicionales atrapadas en el pasado. Herramientas que, pese a venderse a precios elevados y relanzarse cada pocos años con cambios mínimos bajo un nombre nuevo, siguen ejecutando tus juegos dentro de un navegador web disfrazado que devora memoria RAM, da tirones al cargar mapas medianamente grandes y se ahoga en cuanto intentas añadir algo más ambicioso que un efecto básico. **ClockGears Engine rompe de raíz con esa arquitectura:** al estar construido de forma **nativa en C++** sobre OpenGL 3 y Vulkan, el rendimiento deja de ser un obstáculo; tus proyectos corren ligeros, rápidos y fluidos incluso en gráficas integradas modestas.

Pero el rendimiento era solo la mitad del problema. Lo más agotador de las alternativas clásicas siempre ha sido el famoso **infierno de los complementos externos**: pagar una licencia cara para descubrir que el programa base viene deliberadamente limitado, y verse obligado a rastrear, comprar y apilar decenas de *plugins* de distintos autores —rezando para que el orden de carga no corrompa el proyecto ni genere conflictos invisibles— solo para conseguir mecánicas que hoy deberían existir de fábrica. Si querías un combate en tiempo real decente, necesitabas parches; si querías movimiento fluido en 8 direcciones, animaciones que no estuvieran encorsetadas en el eterno y rígido ciclo de 3 fotogramas, o salirte de una cuadrícula fija e inamovible, tenías que pelear contra el propio motor. En ClockGears Engine todo eso nace **integrado en el núcleo desde el primer día**: combate por turnos y Action RPG en tiempo real conviviendo en el mismo proyecto, rejillas elegibles de `16`, `32` y `48 px` con colocación libre fuera de casilla, corte de *spritesheets* a medida, edición visual de *hitboxes* y *hurtboxes* fotograma a fotograma, búsqueda de rutas A*, sistemas de magia con canalizadores y equipo por capas, todo diseñado bajo un mismo techo para funcionar en armonía sin depender de un solo parche de terceros.

A esto se sumaba la condena estética de los "juegos clónicos": esas ventanas genéricas, los menús idénticos que delatan en dos segundos con qué programa se hizo el juego y las resoluciones anticuadas que emborronan el pixel art al estirarse en monitores actuales. ClockGears Engine ataca ese problema de frente integrando un **editor visual WYSIWYG completo** con capas, carpetas, formas libres, menús radiales, HUDs interactivos y acciones tipo eventos para que cada interfaz tenga personalidad propia sin escribir una línea de código, acompañado de soporte nativo para pantallas panorámicas (`16:9` y `21:9`) y escalado entero que mantiene cada píxel impecablemente nítido.

El motivo por el que este motor es público y **100% gratuito, sin regalías ni letra pequeña**, es tan sencillo como honesto: lo estoy forjando para que sea la herramienta definitiva con la que construir mis propios videojuegos de forma rápida, estable y sin límites artificiales. Si todo ese trabajo también puede servirle a otros desarrolladores independientes para crear el RPG o ARPG que siempre soñaron —sin pagar un centavo, sin pelear con *plugins* incompatibles y con la potencia de un motor nativo en C++—, entonces el esfuerzo habrá valido el doble.

### 🏆 La meta: `v1.0-2D-Master`

La **versión 1.0** de ClockGears Engine no espera al final de las 50 fases: **se alcanza al completar el Arco 2 (Fase 20)** y llevará el nombre de **`v1.0-2D-Master`**.

El propósito de los dos primeros arcos es ambicioso y cristalino: **alcanzar la cúspide absoluta del desarrollo 2D *top-down* en pixel art**. Cuando el Arco 2 concluya, el motor será una herramienta tan completa, estable y autosuficiente de serie que permitirá crear desde una aventura clásica minimalista de exploración pura hasta un RPG moderno de altísimo nivel visual y mecánico.

* **Una obra maestra preservable de por vida:** `v1.0-2D-Master` está diseñada para ser una rama sólida, pulida y lista para producción comercial. A partir del Arco 3 el motor se adentra en terrenos mucho más experimentales y complejos (como el renderizado 2.5D y los escenarios tridimensionales). Asegurar primero la perfección absoluta del 2D garantiza que, pase lo que pase en el futuro con los experimentos más ambiciosos, siempre existirá una versión 1.0 impecable que podrá guardarse y usarse durante años para terminar juegos sin miedo a que nada se rompa.
* **Hoja de ruta viva y flexible (fases adelantables):** Aunque el plan maestro está organizado en 7 arcos, **muchas características planeadas para arcos posteriores pueden adelantarse e integrarse directamente en `v1.0-2D-Master`** si aportan un valor inmediato al desarrollo 2D. Esto significa que, incluso sin dar el salto al 2.5D, tecnologías como los efectos de **post-procesado**, el escalado de código abierto **FSR**, mejoras de audio o pulidos de interfaz pueden llegar mucho antes de lo previsto para hacer que el 2D puro brille con acabados modernos en cualquier pantalla.

---

## 📥 Descarga

No necesitas instalar nada más. Descarga el ejecutable compilado directamente desde la pestaña de **Releases**:

[![Descargar última versión](https://img.shields.io/badge/📥_Descargar_ClockGears_Engine-GitHub_Releases-d97706?style=for-the-badge)](https://github.com/krisztsa/ClockGears-Engine/releases)

---

## ✨ Qué incluye

| Módulo | Funciones principales |
| :--- | :--- |
| 🗺️ **Mapas y editor** | Flujo de trabajo clásico por rejillas (`16`, `32` y `48 px`) con colocación libre, árbol de mapas, capas con autotiles, pasabilidad (`○` / `×` / `★`), punto de inicio y prueba rápida con `F5`. |
| 🎬 **Eventos sin código** | Múltiples páginas por evento, interruptores, variables, rutas de movimiento, diálogos con retratos, elecciones, teletransportes y efectos de pantalla (imágenes, tintes y temblor). |
| ⚔️ **Combate dual nativo** | **Por turnos** (AGI, 10 elementos, estados, EXP/oro/drops, editor de tropas 16:9 y panel `F3`) y **ARPG en tiempo real** (4/8 direcciones, hitboxes por frame, esquiva, bloqueo, IA con A* y equipo por capas), conviviendo en el mismo proyecto. |
| 🗃️ **Base de datos** | Actores, clases, habilidades, objetos, equipo, enemigos, tropas, estados, animaciones, tilesets, flora, fauna y eventos comunes en ventana redimensionable por capítulos. |
| 🎞️ **Animaciones** | Editor por ranuras (`Idle`, `Ataque`, `Daño`, `Muerte`, `Buff` y lanzamientos por elemento) con corte en celdas, FPS, bucle, orden aleatorio y prueba en vivo. |
| 🎨 **Identidad y rendimiento** | Iconos pixel art dibujados a mano con escalado entero, tema oscuro redondeado y ejecución nativa en **C++** compatible con OpenGL 3 / Vulkan. |

---

## 🗺️ Hoja de Ruta

El desarrollo avanza en **50 fases** divididas en dos grandes eras: la **Era 2D Master (Arcos 1–2)** que culmina en **`v1.0-2D-Master`**, y la **Era Post-1.0 (Arcos 3–7)** dedicada a la expansión visual 2.5D, audio avanzado, cinemáticas y ecosistema completo.

> [!NOTE]
> **Hoja de ruta viva:** El orden de las fases es orientativo. Cualquier función de los Arcos 3–7 que mejore el flujo de trabajo 2D (como post-procesado, FSR o mejoras del editor) puede **adelantarse e incluirse antes de lo previsto en `v1.0-2D-Master`**.

**Leyenda:** ✅ Hecha · 🔧 En curso · ⏳ Planeada · 🚀 **Update grande** · 🏆 **Hito Mayor**

| Arco | Fases | Enfoque | Estado |
| :--- | :---: | :--- | :---: |
| **Arco 1** | 1 – 11 | Núcleo del motor, ARPG, Menús WYSIWYG, Magia y Exportación | ✅ Hecha (`11/11`) |
| **Arco 2** | 12 – 20 | 🏆 **`v1.0-2D-Master`** — Cúspide del motor 2D, fase `Plugins?`, Clima y Ciclo día/noche | 🔧 En curso 1/9 |
| **Arco 3** | 21 – 35 | *Post-1.0:* Motor visual avanzado (Iluminación, Partículas, Post-proceso, Diorama 2.5D, HDR, FSR/DLSS) | ⏳ Planeado |
| **Arco 4** | 36 – 42 | *Post-1.0:* Interfaz avanzada, personalización del editor y limpieza visual total | ⏳ Planeado |
| **Arco 5** | 43 – 45 | *Post-1.0:* Audio avanzado, API de código estable y editor de cinemáticas | ⏳ Planeado |
| **Arco 6** | 46 – 48 | *Post-1.0:* Exportación dedicada a PC, Android, Web, macOS e integraciones | ⏳ Planeado |
| **Arco 7** | 49 – 50 | *Post-1.0:* Calidad, beta y lanzamiento **v2.0 Maestro Relojero** | ⏳ Planeado |

### 🥇 Era 1.0: Camino a `v1.0-2D-Master`

<details>
<summary><b>📂 Ver Arco 1: Núcleo del motor (Fases 1–11) — 🔧 En curso</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **1** | Base y rebranding ✅ | Rebranding completo a ClockGears Engine · créditos de Kris'ZtS · icono propio · compilación aislada en un solo `.exe`. |
| **2** | Interfaz clásica y tema Dark ✅ | Barra superior de accesos rápidos · tema ClockGears Dark · iconos pixel art · selectores y validación en vivo. |
| **3** | Mapas y rejilla ✅ | Rejillas de 16, 32 y 48 · colocación libre · importar imágenes · árbol de mapas · deshacer/rehacer y herramientas de dibujo. |
| **4** | Eventos sin código ✅ | Editor visual de eventos · páginas, condiciones y disparadores · interruptores y variables · pestaña Code opcional. |
| **5** | Base de datos ✅ | Actores, clases, habilidades, objetos, equipo, enemigos, tropas y estados · importar/exportar assets y búsqueda. |
| **6** | Tilesets y colisiones ✅ | 9 ranuras (`A1–A5`, `B–E`) · máscara `○` / `×` / `★` · 4 direcciones, arbusto, mostrador, escalera, daño y terreno 0–7. |
| **7** | Sistema narrativo ✅ | Ventana de mensajes · códigos de escape · retratos con expresiones · historial · modos AUTO y SALTAR · vista previa en vivo. |
| **8** | Combate por turnos, iconos y animaciones ✅ | Combate por turnos con AGI, 10 elementos fijos y panel `F3` · editor de animaciones por ranuras · editor de tropas 16:9 con escala x1–x6 y prueba directa · nueva Base de Datos en dos columnas · iconos pixel art hechos a mano. |
| **9A** | Combate en tiempo real (ARPG) ✅ | Modo Por turnos / ARPG por proyecto o mapa · 4/8 direcciones · animaciones por acción · ratón y teclado · esquiva, bloqueo e invulnerabilidad · editor visual de hitboxes/hurtboxes por frame · IA con búsqueda de ruta A* y zonas de detección · equipo ARPG por capas · herramientas (hacha, pico, pala, azada) · habilidades físicas con recurso propio · depuración `F3`. |
| **9B** | Menús del juego y menú principal ✅ | Pantalla de título, opciones, guardado/carga, créditos y Game Over personalizables · estilos de ventana (9-patch, bordes, opacidad) · HUD interactivo y menús ilimitados (listas, cuadrículas, carrusel, rueda radial) · editor visual WYSIWYG con capas, carpetas, acciones tipo eventos, zoom manual y plantillas · capas con nombre en mapas · temas Dark/Latón con estilo Neón Cobre · nuevo icono, versión `Alpha-0.0.4`, pantalla de carga y Administrador de proyectos · soporte UTF-8 y pantallas 16:9 / 21:9. |
| **10** | Magic Update ✅ | Hechizos modulares con 10 elementos y 8 estados · sistema de canalizadores (Grimorios por elemento/estado con desbloqueo por nivel, Báculos universales y objetos canalizadores) · barra rápida 1–9 en ARPG y comando Grimorio en turnos · sistema de prefabs de eventos · buscador de eventos por nombre. |
| **11** | Exportación, inputs y Port Nativo a Android ✅ | Exportación a Windows, Linux, Web y Android (APK/AAB) con presets · **Port Nativo del editor CGE a Android** · reestructuración visual de paneles heredados de Godot · editor de inputs (teclado, ratón, mando y táctil) · apartado Android System para configurar controles táctiles con sprites propios. |

</details>

<details>
<summary><b>📂 Ver Arco 2: El motor 2D definitivo, "Plugins?" y lanzamiento 🏆 v1.0-2D-Master (Fases 12–20)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **12** | Mecanismos, Eventos y Mapas Multi-Género ✅ | **Mecanismos (`.cge_mec`):** editor visual sin código con composición por piezas (sprites multi-tile, colisiones, áreas, barras, luces, cronómetros), variables propias, Estados, Disparadores y lógica de 2 columnas, integrado en la Fábrica de eventos.<br>**Eventos avanzados e interacción directa:** activación por **clic, toque y puntero sobre la pantalla** (recolección, minería, botones en el mundo y apuntado con cursor) · ramas anidadas, bucles, etiquetas, saltos y comentarios · copiar, pegar y buscar comandos · seguidores del grupo · control avanzado de cámara y scroll.<br>**Mapas y físicas 2D:** soporte nativo tanto para vista cenital como para **vista lateral, plataformas y exploración interconectada (*metroidvania*)** con gravedad, salto, doble salto, salto en pared, *coyote time* y transiciones entre salas · autotiles A1–A4, regiones, capas y exportación de mapas. |
| **13** | Inventario, Crafteo, Cultivos, Economía y Tiempo ✅ | **Economía y Comercio:** editor visual de tiendas con stock limitado/renovable, descuentos por reputación o eventos, compra/venta con fluctuación de precios, monedas múltiples (oro, gemas, fichas, trueque) y cofres/bancos de almacenamiento.<br>**Inventario Avanzado:** gestión por peso, volumen o ranuras limitadas con penalizaciones configurables, categorías personalizables, objetos clave irrompibles, pilas máximas, ordenación automática y filtros rápidos.<br>**Crafteo y Recetas:** sistema de recetas desbloqueables, ingredientes múltiples, subproductos, calidad de resultado (normal/superior/maestro), estaciones de trabajo requeridas (yunque, mesa de alquimia, fogata) y tiempos de fabricación.<br>**Terreno y Agricultura:** arado de tierra, siembra por estación, riego manual o automático, fertilizantes, fases visuales de crecimiento día a día, marchitado, herramientas con consumo de energía/resistencia y recolección por botón de acción o clic/toque directo.<br>**Sistema de Tiempo Base:** reloj interno configurable (tiempo real escalado o por acciones), ciclo de día y noche, calendario con días de la semana y meses, estaciones del año y clima dinámico por mapa (sol, lluvia, tormenta, nieve, niebla) con efectos jugables. |
| **14** | 🚀 Misiones, Flora, Fauna, Ecosistemas y Vida NPC 🔧 | **Flora, Fauna Viva y Ecosistemas (14-D):** nodos de recursos (árboles, vetas minerales, plantas, pesca) con ciclos de crecimiento y regeneración por fases (brote, joven, floración, madura/fruto, latente/marchita) y fotoperiodo (día/noche) sincronizados con días, clima y estaciones · fauna autónoma construida sobre el núcleo de IA de la Fase 9B (búsqueda de ruta A\*, 4/8 direcciones, zonas de detección, hitboxes y animaciones por acción: dormir/hibernar, comer/beber, cazar, huir, patrullar, manadas y rastreo de huellas) · clasificación biológica y ecológica por etiquetas (`mamifero`, `ave`, `reptil`, `anfibio`, `pez`, `insecto`, `aracnido`, `crustaceo`, `molusco`, `anelido`; flora y hongos: `hierba`, `flor`, `arbusto`, `arbol_caduco`, `conifera`, `helecho/musgo`, `raiz/tuberculo`, `hongo`, `planta_acuatica`) combinables con tamaño, dieta, medio y ciclo de actividad · crecimiento y metamorfosis animal por días del reloj.<br>**Estaciones, Festividades y Estado del Mundo (14-D):** estaciones del año (Primavera, Verano, Otoño, Invierno) integradas con el reloj global y compatibles con el sistema de `Bucle` · cambio dinámico de tileset por estación o por comando sin duplicar mapas · sistema de festividades por mapa con prioridad sobre las rutinas diarias de NPCs · comandos unificados en Eventos de mapa, Eventos Globales y Mecanismos para cambiar tileset, clima, hora/día/estación y activar/desactivar festividades · condiciones de aparición en Mecanismos (por ítem, interruptor, variable, estación, festividad, hora o ejecución de otro evento/mecanismo).<br>**Vida NPC, Rutas Visuales y Bucle Temporal (14-C):** editor independiente de `NPCs` en la barra superior con estilo unificado CGE · sistema de apariencias (*outfits*) con editor completo de spritesheets por apariencia y ventana modal selectora de animaciones con buscador y categorías (`Movimiento`, `Cotidianas`, `Clima y Emociones`, `Personalizadas`) compartida con Actores · trazador visual de rutas en subventana amplia sobre el mapa (estilo *Transferir Jugador*) con rutas guardadas por nombre, condiciones de día/hora/clima/festividad, acciones por nodo (espera, dirección, cambio de apariencia, comandos de evento), manejo de bloqueos y transferencia entre múltiples mapas · reloj global con contador de días y pestaña `Bucle` en `Base de Datos → Sistema` (máximo de días, hora de inicio del Día 1, reinicio automático o Evento Global al fin de ciclo, reinicio sincronizado de NPCs/eventos y persistencia selectiva de datos del jugador) · propiedades de objetos interactivos (*Smart Objects*: sillas, camas, fogatas, mostradores, madrigueras) en Eventos y Mecanismos con control de ocupación, prioridad de rutinas y detección mutua (`Detectar NPC en radio / casilla`) · afinidad, amistad/romance, regalos favoritos, diálogos dinámicos y eventos de vínculo.<br>**Seguimiento, Enciclopedias y Forja de Interfaces (14-A · 14-B · WYSIWYG 1:1):** gestor de misiones principales, secundarias y desafíos con objetivos múltiples y ramificados, pasos ocultos, progreso automático (recolección/crafteo), fallos, recompensas (EXP, monedas múltiples, ítems, recetas) y componente `Rastreador de Misión` en el HUD · diario de viaje y notas narrativas por categoría con indicador de no leído · bestiario progresivo unificado (enemigos, flora y fauna) con siluetas (`???`), niveles de descubrimiento (Nv. 0–3), registro automático de encuentros, conteos, debilidades y drops · enciclopedia de objetos, materiales y recetas · marcadores personalizables en el mapa · pantallas independientes `Misiones`, `Diario` y `Bestiario` editables en Forja de Interfaces con plantillas dedicadas, renderizado 1:1 en `F5`, comandos en `4_ Menús y Sistema`, Mecanismos e `Insertar comando de interfaz`, y persistencia completa en `.cgsave`.<br>**Calidad de Vida RPG:** formación y orden del grupo, pantalla de guardado con miniatura/captura del mapa y resumen de partida, selector de dificultad (ajustable al inicio o en vivo) y editor de créditos avanzados. |
| **15** | ✨ **Diorama 2.5D, Iluminación y Post-Procesado (`Beta 0.7.0` — Parte 1)** ⏳ | **15-A · Modo Híbrido Diorama 2.5D (Aislado del 2D Clásico):** selector de estilo visual al crear proyecto (`2D Clásico` congelado e intacto vs `Diorama 2.5D`) · `Gestor Diorama 3D` estilo Base de Datos (Cámara con `Pitch`, `Yaw 360°`, `FOV`, `Zoom` y silueta automática al quedar tapado) y alternador de barra de herramientas (`Clásica | 3D`) · **Modelos Base** pintables con tilesets 2D (`Base Paint` y `Deco Paint`: cubo, cubo curvo, rampa, cilindro, hexágono, valla, escalera y `.glb`/`.obj`) · **Props 3D** de **Blockbench / Blender** (`.glb`, `.gltf`, `.obj`) con filtrado pixel-art `Nearest` forzado, control de rugosidad/brillo (`Roughness`) y registro de objetos guardados con miniatura en vivo · sprites 2D erguidos (`Billboard` fijo, en eje Y o completo) con sombra, balanceo con viento y compatibilidad total con Eventos y Mecanismos 3D.<br>**15-B · Iluminación y Post-Procesado Cinematográfico:** luces puntuales, direccionales y focos conectados al reloj/clima de la Fase 13 + modo `Interior Cerrado` · pila de efectos configurables sin shaders: *Bloom* HDR selectivo, *Color Grading* / LUTs, viñeta dinámica, distorsión de agua/calor, *Tilt-Shift / Depth of Field*, niebla volumétrica, *God Rays* y presets de escena con 1 clic · integración de escalado abierto **FSR**, soporte **HDR10 / HDR10+** y perfiles de rendimiento (`Ligero` / `Equilibrado` / `Alto`). |
| **16** | Progresión, Clases y Construcción (`Beta 0.7.0` — Parte 2) ⏳ | **Clases y Desarrollo:** sistema de clases, subclases y multiclase con cambio libre o en gremios · árboles de habilidades visuales con nodos de requisitos, ramas excluyentes y mejoras pasivas/activas · curvas de EXP personalizables por clase o personaje · ascensos, promociones y desbloqueo de rangos.<br>**Equipamiento Modular:** slots de equipo totalmente configurables por proyecto (armas, armaduras, accesorios, amuletos, herramientas), requisitos de clase/nivel y bonificaciones condicionales.<br>**Progresión de Exploración:** desbloqueo de habilidades de movilidad y herramientas clave (doble salto, dash, gancho, romper rocas, nadar, encoger) integradas con el mapa para diseño *Metroidvania* y mundos interconectados.<br>**Construcción en el Mapa (2D y Diorama 2.5D):** colocación libre o en cuadrícula de estructuras, muebles, bloques, estaciones de trabajo, cercas, caminos, trampas y defensas directamente en partida · modo de edición/demolición, consumo de materiales y automatización básica (aspersores, recolectores, generadores). |
| **17** | Combate Profundo, Jefes y Animaciones II ⏳ | **Animaciones y Arte Versátil:** soporte nativo tanto para **pixel art estricto** como para **gráficos HD / no-pixel-art** (sprites de alta resolución, escalado limpio sin artefactos y animación esquelética 2D) · editor de línea de tiempo con duración individual por fotograma, *triggers* exactos de golpe/daño/invencibilidad/muerte, sonidos, partículas y flashes por frame.<br>**Combate Multi-Estilo:** editor de fórmulas matemáticas con validación en vivo y variables personalizadas · críticos, evasión, precisión, costes múltiples (MP/TP/HP/objetos), tiempos de recarga (*cooldowns*), pasivas reactivas, habilidades encadenadas, invocaciones, contraataques y cobertura de aliados.<br>**Acción Rápida (ARPG):** esquive/*dash* con fotogramas de invencibilidad (*i-frames*), gestión de estamina, combos encadenados con ventanas de cancelación, proyectiles con físicas y cajas de impacto (*hitboxes/hurtboxes*) precisas.<br>**Cacería de Jefes Complejos:** jefes multifase con cambios de patrón y escenario, **partes rompibles** con salud y debilidades elementales/físicas independientes, colocación de trampas, aturdimiento y obtención de materiales exclusivos al romper partes.<br>**Combate Alternativo y Narrativo:** soporte nativo para **caja de esquive (*bullet-hell*)** con patrones de proyectiles configurables y opciones de resolución pacífica (actuar, inspeccionar, negociar, perdonar y seguimiento de rutas morales). |
| **18** | 🚀 **Cronómetro Update** ⏳ | **Sistemas de Turno Seleccionables:** alternancia nativa por proyecto entre combate por turnos clásico, **ATB** (Active Time Battle con modo activo o espera) y **CTB / Ticks** (turnos dinámicos por velocidad y peso de habilidad) · barra/cola visual de orden de turnos con vista previa de retrasos o adelantos.<br>**Automatización y Balance:** modo auto-batalla con tácticas configurables por personaje (ofensivo, curación, ahorrar MP) · **simulador integrado de batallas** para correr cientos de combates automáticos, detectar desequilibrios y generar gráficas de curvas de dificultad.<br>**Roguelike y Generación Procedural:** generador modular de salas, pasillos y mazmorras con reglas de conexión, biomas y semillas reproducibles · sistemas de oleadas configurables · selección de mejoras/bendiciones al limpiar salas y **meta-progresión** persistente entre partidas (*runs*). |
| **19** | 🚀 **¿Plugins? y Automatización** ⏳ | **Todo lo que normalmente exige decenas de complementos externos, integrado de forma nativa:**<br>**• Automatización del Editor:** presets instantáneos de movimiento (2, 4, 6 y 8 direcciones + plataforma), generación de puertas, cofres, interruptores y teletransportes en un clic, plantillas de eventos comunes reutilizables y auto-conexión de controles (teclado, ratón, mando y táctil).<br>**• Exploración y Mapa:** sonidos de pisadas dinámicos según el terreno, huellas, polvo y salpicaduras · niebla de guerra (*Fog of War*) · minimapa dinámico y brújula · colisión por píxeles opcional · puzles listos para usar (empujar bloques, interruptores de peso, trepar, nadar) · globos de diálogo flotantes sobre NPCs, indicadores contextuales de interacción, reflejos en agua/espejos, viaje rápido (*Fast Travel*) y sistema de vehículos/monturas.<br>**• Combate Cinemático:** editor visual de secuencias de acción, cámara dinámica en batalla con zoom y paneo automático, transiciones de combate personalizables, sistema de **Ruptura y Escudos (*Break Shield*)**, barra de Límite/Overdrive, ataques combinados entre aliados, vista previa de daño antes de atacar, cambio de personajes en mitad del combate, robo y aprendizaje de habilidades enemigas (*Blue Magic*) y terrenos de batalla con efectos pasivos.<br>**• Equipo Especial y Extras:** reliquias/artefactos que alteran reglas del juego, ranuras de gemas/runas (*Sockets*), durabilidad y reparación, sistema de forja y mejora (`+1`, `+2`...), bonificaciones por sets de armadura, maestría por uso de armas y tablas de botín ponderadas · voces de texto por personaje, animación de letras (onda, temblor, arcoíris) y *Word Wrap* automático, elecciones con temporizador, minijuegos integrados (pesca, ganzúas, QTEs), reputación/facciones, notificaciones emergentes (*toasts*) y galería de arte / reproductor musical (*Jukebox*). |
| **20** | 🏆 **Crónicas Update (`v1.0-2D-Master`)** ⏳ | **Sistemas Meta y Rejugabilidad:** soporte nativo para **bucles temporales de varios días** (reinicio controlado del mundo, mapas y rutinas conservando objetos clave, conocimiento y progreso seleccionado) · sistema interno de **logros y trofeos** con notificaciones · modo ***New Game+*** con reglas configurables de qué se hereda y selector de capítulos.<br>**Scripting Opcional (GDScript Avanzado):** soporte **100 % opcional de GDScript** para llevar mecánicas, físicas o sistemas a medida a precisión extrema sin afectar el flujo visual · comando **`Ejecutar código (GDScript)`** integrable en cualquier evento o mecanismo con editor embebido y resaltado de sintaxis · sección opcional de **Scripts Globales** para definir funciones reutilizables desde todo el proyecto · API oficial estable **`CG`** (`CG.player`, `CG.map`, `CG.vars`, `CG.inventory`, `CG.currency`, `CG.open_shop`, `CG.craft`) desacoplada de las tripas internas del motor · aislamiento seguro de errores en `F5` con reportes claros por línea para que un script defectuoso nunca tumbe el editor.<br>**Plantillas de Inicio 1-Clic:** proyectos base jugables y listos para modificar por género (JRPG clásico, ARPG, Metroidvania, Granja/Simulador de vida y Terror/Aventura, tanto en `2D Clásico` como en `Diorama 2.5D`) demostrando todo el potencial del motor.<br>**Cierre y Congelación `v1.0-2D-Master`:** perfilador integrado de rendimiento (FPS, memoria, tiempo de eventos y renderizado), auditoría y optimización final, empaquetado y exportación definitiva pulida, y **congelación estable de la versión 1.0 definitiva** para crear cualquier género antes de iniciar el salto al 3D completo en el Arco 3. |

### 🌌 Era Post-1.0: Expansión Visual 2.5D y Evolución (Fases 21–50)

<details>
<summary><b>📂 Ver Arco 3: Motor visual avanzado, IA y Diorama 2.5D (Fases 21–35)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **21** | Iluminación 2D avanzada | Sombras dinámicas proyectadas por tiles y sprites · mapas de normales 2D · máscaras de luz · materiales emisivos. |
| **22** | Partículas con física | Colisión real con tiles y plataformas · sub-emisores · estelas · campos de viento/fuerza · presets y vista previa en vivo. |
| **23** | Editor Visual de Shaders | Grafo de nodos sin código para materiales reactivos · agua con distorsión, disolución, contornos y shaders por entidad o mapa. |
| **24** | 🚀 **Péndulo Update** | Atmósfera física avanzada · niebla volumétrica, rayos de sol (*god rays*), reflejos dinámicos en agua y biblioteca de VFX/shaders listos. |
| **25** | Animación 2D esquelética | Huesos e IK en 2D · deformación de mallas · mezcla de animaciones · *hitboxes* ligadas a huesos para jefes y personajes HD. |
| **26** | Cámara y escena 2.5D | Perspectiva inclinada · rotación libre o en pasos de 90° · sprites *billboard* con profundidad real · seguimiento suave. |
| **27** | Mapas 2.5D | Tiles con altura y extrusión · escaleras y desniveles reales · techos ocultables al entrar · importación de modelos 3D low poly (`glTF`). |
| **28** | Luz y sombras 2.5D | Sombras proyectadas reales · *lightmaps* horneados · iluminación global ligera · reflejos planares en agua coherentes con día/noche. |
| **29** | Óptica cinematográfica | Profundidad de campo (DoF) y *tilt-shift* real · bokeh · enfoque automático por eventos · desenfoque dinámico en diálogos. |
| **30** | 🚀 **Diorama Update** | Estilo propio **Diorama 2.5D** (pixel art sobre escenarios 3D) · plantillas, presets de cámara/luz y mapa demo jugable. |
| **31** | Escalado moderno | Integración de FSR, Intel XeSS y NVIDIA DLSS con detección de hardware · resolución dinámica y nitidez *pixel-perfect*. |
| **32** | Físicas 2D/2.5D extendidas | Cuerpos rígidos avanzados · cuerdas, cadenas y resortes · terrenos/tiles destructibles · fluidos interactivos. |
| **33** | IA visual de enemigos y jefes | Árboles de comportamiento y máquinas de estados sin código · *pathfinding* con saltos/plataformas · patrones de fases para jefes. |
| **34** | Perfilador y rendimiento | Perfilador en vivo (CPU/GPU/VRAM) · *culling* y *batching* automático · atlas de texturas · presets Bajo/Medio/Alto y límite de FPS/VSync. |
| **35** | 🚀 **Cristal de Cuarzo Update** | Panel único de calidad gráfica · benchmark automático · modo foto con cámara libre · captura y grabación integrada. |

</details>

<details>
<summary><b>📂 Ver Arco 4: Sistemas narrativos, Mundos dinámicos y UX Pro (Fases 36–42)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **36** | Generación procedural | Editor visual de salas y biomas aleatorios · semillas reproducibles · reglas de conexión para *roguelikes* y mazmorras dinámicas. |
| **37** | Misiones y facciones | Editor de cadenas de misiones con ramas · diario automático · sistema de reputación entre facciones con consecuencias en el mundo. |
| **38** | Diálogos ramificados Pro | Editor de conversaciones por nodos · expresiones dinámicas · variables incrustadas · historial y soporte para doblaje/voces. |
| **39** | UI reactiva y Data-Binding | Evolución del editor WYSIWYG: enlaces directos a cualquier dato del motor · skins *9-patch*, animaciones de transición y widgets reutilizables. |
| **40** | Espacio de trabajo y Modo Zen | Paneles acoplables y ventanas flotantes · perfiles de layout guardables · búsqueda global instantánea · Modo Zen de mapeo. |
| **41** | Accesibilidad y localización | Modos de daltonismo y escalado de fuentes · remapeo completo de controles · gestor de idiomas (CSV/JSON) con cambio en vivo. |
| **42** | 🚀 **Relojería Update** | Editor bilingüe (ES/EN) · tutorial interactivo y documentación integrada · modo ventana compacta · pulido integral de UX. |

</details>

<details>
<summary><b>📂 Ver Arco 5: Audio adaptativo, Modding y Cine (Fases 43–45)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **43** | Audio profesional | Música adaptativa por capas (exploración/combate) · bucles con *crossfade* · buses · sonido posicional 2D/2.5D · *reverb* y *ducking*. |
| **44** | API estable, Plugins y Modding | Pestaña Code con API congelable · plugins para el editor · soporte nativo de paquetes de mods (`.cge_mod`) para los juegos creados. |
| **45** | 🚀 **Telón Update** | Editor de cinemáticas con línea de tiempo multipista (cámara, animaciones, diálogo, partículas, audio) y exportación a vídeo. |

</details>

<details>
<summary><b>📂 Ver Arco 6: Multijugador y Ecosistema de Plataformas (Fases 46–48)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **46** | Multijugador local y red | Cooperativo local y pantalla dividida · sincronización de entidades y eventos en red · lobbies y chat opcional. |
| **47** | Expansión de plataformas | Exportación nativa para Linux, macOS y Web (HTML5) · empaquetado AAB y firma automática para Google Play. |
| **48** | Tiendas y consolas | Integración con Steam (logros, Workshop, guardado en la nube) e itch.io · paquete base de preparación para consolas. |

</details>

<details>
<summary><b>📂 Ver Arco 7: Cierre Post-1.0 (Fases 49–50)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **49** | Calidad y beta pública | Suite de pruebas automáticas de regresión · manual técnico completo · sistema de reportes de fallos. |
| **50** | 🏆 **Maestro Relojero 2.0 Update** | API final congelada · proyecto *showcase* multi-género 2D/2.5D · lanzamiento oficial de la era completa. |

</details>

---

## 🛠️ Cómo compilar

<details>
<summary><b>Ver requisitos y comando de compilación (Windows)</b></summary>
<br>

Compilar el motor es posible siempre dentro de los términos de la licencia. Necesitas **Python 3.8+**, **SCons** (`pip install scons`) y un compilador de C++ (**MSVC** o **MinGW-w64**):

```bash
scons platform=windows target=editor arch=x86_64 -j8
```

</details>

---

## 📜 Licencia

ClockGears Engine cuenta con una **licencia propia** para las modificaciones y el código original de **ClockGears Studio**, y conserva la **licencia MIT** del código base de [Godot Engine](https://godotengine.org).

* ✅ **Permitido sin pedir permiso:** Usar el editor para crear, distribuir, publicar o vender tus juegos (incluyendo el runtime exportado). **Sin regalías, sin pagos y sin suscripciones.** Tus juegos te pertenecen.
* ⛔ **No permitido sin permiso escrito de Kris'ZtS:** Copiar, redistribuir, vender, sublicenciar o publicar el editor ClockGears Engine, su código fuente o versiones modificadas, en todo o en parte de lo creado por ClockGears Studio.
* 🧩 **Código de Godot Engine:** Mantiene su licencia MIT y sus avisos de copyright originales (`© 2014-presente Godot Engine contributors`, `© 2007-2014 Juan Linietsky, Ariel Manzur`).

Consulta el texto completo en [`LICENSE-CLOCKGEARS.txt`](./LICENSE-CLOCKGEARS.txt) o desde el editor en **Ayuda → Acerca de → Licencia**.

---

<div align="center">

**Creado por Kris'ZtS · ClockGears Studio (2026)**

[![GitHub](https://img.shields.io/badge/GitHub-ClockGears--Engine-181717?logo=github)](https://github.com/krisztsa/ClockGears-Engine)
[![YouTube](https://img.shields.io/badge/YouTube-Kris'ZtS-dc2626?logo=youtube&logoColor=white)](https://www.youtube.com/@KrisZtS)

</div>
