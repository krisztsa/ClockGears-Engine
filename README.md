<div align="center">

# ⚙️ ClockGears Engine

**Motor de videojuegos 2D y Diorama 2.5D — Gratuito, nativo en C++ y sin regalías.**

[![Última versión](https://img.shields.io/github/v/release/krisztsa/ClockGears-Engine?include_prereleases&label=Versión&color=d97706)](https://github.com/krisztsa/ClockGears-Engine/releases)
[![Descargas](https://img.shields.io/github/downloads/krisztsa/ClockGears-Engine/total?label=Descargas&color=b45309)](https://github.com/krisztsa/ClockGears-Engine/releases)
[![Precio](https://img.shields.io/badge/Precio-100%25%20Gratuito-16a34a)](https://github.com/krisztsa/ClockGears-Engine/releases)
[![Base](https://img.shields.io/badge/Base-C%2B%2B%20%2F%20Godot%20Fork-478cbf)](https://godotengine.org)
[![Meta 1.0](https://img.shields.io/badge/Meta%201.0-v1.0--Master%20(Arco%202)-ea580c)](#-la-meta-v10-master)
[![Progreso](https://img.shields.io/badge/Progreso-Fase%2014%20%2F%2035-c2410c)](#-hoja-de-ruta)
[![YouTube](https://img.shields.io/badge/YouTube-@KrisZtS-dc2626?logo=youtube&logoColor=white)](https://www.youtube.com/@KrisZtS)

<br>

[📥 Descargar](#-descarga) • [🎯 Propósito y v1.0](#-por-qué-existe-clockgears-engine) • [✨ Qué incluye](#-qué-incluye) • [🗺️ Hoja de Ruta](#-hoja-de-ruta) • [🛠️ Compilar](#️-cómo-compilar) • [📜 Licencia](#-licencia)

</div>

---

> [!WARNING]
> **AVISO SOBRE GRATUIDAD Y ESTAFAS:** ClockGears Engine es **completamente gratuito**. Se creó para que cualquiera pueda desarrollar videojuegos sin pagar licencias ni suscripciones. Solo existe una opción voluntaria de donaciones fuera del programa. **Si alguien te cobró por este motor, has sido estafado.** La única vía oficial de descarga es este repositorio de GitHub.

## 📖 ¿Qué es ClockGears Engine?

**ClockGears Engine** es un motor de videojuegos **2D y Diorama 2.5D multi-género** construido en **C++** modificando directamente el código fuente de Godot Engine. Combina la inmediatez de un editor visual moderno con el rendimiento nativo de un motor profesional, pensado para que puedas diseñar, probar y publicar un videojuego completo **sin programar sistemas desde cero y sin pagar licencias ni regalías**.

Aunque nació con bases sólidas para RPG y Action RPG, **ClockGears Engine** permite abarcar desde aventuras cenitales, *roguelikes*, simuladores de vida/granja y mundos vivos con rutinas de NPCs, hasta plataformas, *metroidvanias*, cacería de jefes complejos o escenarios híbridos **Diorama 2.5D** con modelos de **Blockbench / Blender** y sprites pixel-art —todo integrado en un único programa para **Windows y Android**.

- **Estado actual (`Beta 0.6.8` — Fases 1–14 + Expansión 2D, Herramientas y Paper-Doll Studio 2.0):** Completamente funcional para crear, probar (`F5`) y exportar juegos de principio a fin en Windows (`.exe`) y Android (`.apk`) con su formato nativo (`.cge` / `.cgs`), editor de mecanismos (`.cge_mec`), eventos avanzados, sistemas de economía/tiempo/clima, simulación de vida de NPCs, flora/fauna autónoma, atmósfera 2D avanzada, sistema modular de Herramientas/Artefactos, `Paper-Doll Studio 2.0` y su propio editor móvil (`CGE Android`).

---

## ✅ Ya Disponible en `Beta 0.6.8`

### ⚙️ 1. Sistema de Mecanismos (`.cge_mec`) y Eventos Avanzados (Fase 12)
- **Mecanismos Reutilizables:** Editor visual dedicado para crear entidades multi-tile complejas (calderas, trampas, cofres animados, estructuras interactivas o jefes) con piezas anidadas, clips de animación propios, variables locales, Estados, Disparadores y hoja lógica de 2 columnas (`SI` | `HACER`).
- **Interacción Directa y Flujo Pro:** Disparadores por clic, toque y puntero (`Hover`, rango por tiles, `Mirar hacia el puntero`), ramas anidadas, bucles, etiquetas, copiar/pegar bloques, seguidores del grupo y físicas nativas tanto cenitales como laterales (*plataformas / metroidvania*).

### 🎒 2. Economía, Crafteo, Agricultura y Tiempo Dinámico (Fase 13)
- **Economía e Inventario:** Tiendas con stock y precios dinámicos, monedas múltiples, bancos/cofres, inventario por peso/volumen/ranuras y sistema de recetas con estaciones de trabajo y calidades de resultado.
- **Agricultura y Clima:** Arado, siembra por estación, riego, fases de crecimiento, reloj interno configurable, ciclo día/noche, calendario y clima dinámico (`Despejado`, `Lluvia`, `Tormenta`, `Nieve`, `Niebla`, `Bruma baja`, `Brisa/Tormenta de arena`).

### 🌍 3. Mundo Vivo, Red de Vida NPC y Enciclopedias (Fase 14)
- **Vida NPC y Bucle Temporal:** Editor dedicado de `NPCs` con múltiples apariencias (*outfits*), trazador visual de rutas multi-mapa sobre el lienzo, jerarquía semántica de rutinas con interrupciones en tiempo real, simulación *off-screen*, *Smart Objects* (sillas, camas, fogatas, mostradores), afinidad/vínculos y sistema de **bucles temporales de varios días**.
- **Ecosistema Dinámico:** Estaciones del año (`Primavera`, `Verano`, `Otoño`, `Invierno`) con cambio automático de tileset sin duplicar mapas, festividades locales, flora regenerativa sincronizada con el reloj/clima y fauna autónoma con etiquetas biológicas e IA de patrulla, pastoreo, caza y huida.
- **Seguimiento y Forja de Interfaces:** Gestor de misiones con rastreador HUD, diario de viaje, bestiario progresivo con siluetas (`???`), enciclopedia y pantallas editables en la Forja WYSIWYG con renderizado 1:1 en `F5`.

### 🌫️ 4. Atmósfera 2D, Pestaña `P.E` y `Tilesets` Pro (`Beta 0.6.8`)
- **Efectos y Partículas (`Base de Datos`):** Nueva categoría unificada con **Animaciones**, **Partículas** (*Luciérnagas, Motas de polvo, Hojas, Pétalos, Cenizas, Chispas*), **Luces y Formas** (*Circular, Cónica/Foco, Ventana, Antorcha*), **Atmósfera y Nubes** (shader continuo sin costuras, sombras de nubes, rayos solares y degradados por hora) y **Post-Procesado ligero 2D** (viñeta, linterna, grano sutil y transiciones por evento).
- **Mapeo de Precisión (`P.E` + Sombra 1:1 + ColorPicker CGE):** Pestaña dedicada `P.E` con `Inspector de P.E` en capa totalmente aislada de los tiles (jamás borra el suelo), pincel de sombra 1:1 de `2` a `32 px` en micro-celdas `2×2 px` y selector de color global con estética ClockGears en todo el motor.
- **Tilesets Avanzados:** Configurador de **Autotile Manual** con vista previa `5×5`, **Reflejos en Agua (`Refl`)** recortados en tiempo real en `F5` (con soporte *Solo visible en reflejo*) y **Editor Vectorial** de colisiones y reflejos con hasta 4 formas por tile (7 figuras geométricas y polígono libre).

### 🧰 5. Herramientas/Artefactos, `TilePicker` Multi-Tamaño y `Paper-Doll Studio 2.0` (`Beta 0.6.8`)
- **Herramientas, Artefactos, Emblemas y `Tool Tags`:** Sistema sin código disponible en **2D Clásico** y **ARPG** con roles (*Activa, Alternable, Pasiva*), economías y cargas recargables, Emblemas/Portadores con ranuras opcionales por color, etiquetas semánticas editables (`Tool Tags`) y **10 módulos apilables** (*Gancho/Switch Hook, Cono de Viento/Imán, Proyectil Avanzado, Vehículo/Travesía con estacionamiento, Percepción/Luz/Sonar, Instrumento de Melodía y Radio de Frecuencias, Cámara Fotográfica, Lupa/Escáner, Modificadores Reactivos* e *Invocar Mecanismo*).
- **`TilePicker` Global Multi-Tamaño y `Paper-Doll Studio 2.0`:** Selector de sprites libre (`W×H` independiente, memoria por hoja y arrastre multi-celda), motor de escalado **`Píxel limpio`** que conserva contornos de `1 px` y paleta sin borrosidad ni *mixels*, y `Paper-Doll Studio` interactivo sobre los **actores reales en sus 4 direcciones**, con redimensionado en lienzo y **Timeline de Frames (*bobbing*)**.
- **Forja de UI, Foco Blindado e Integración Total:** Pantalla editable `Menú de Herramientas`, widgets HUD de **Ranuras Rápidas (`1–4`)**, **Rueda Radial en vivo (`Tab`)** y **Marco de Emblema**, overlays de Cámara/Radio/Melodía, **Gestor Central de Foco** para teclado/mando en todos los menús, y conexión completa con **Eventos** (comandos, condiciones, visibilidad por percepción/foto/reflejo y trigger por `Tool Tag`), **NPCs**, **Mecanismos**, **Crafteo** y **Tiendas**.

---

## 🚧 En Estado de Implementación: Fase 15 (`Beta 0.7.0` en camino)

Actualmente hemos dado el salto a la **Fase 15**, adelantando e integrando en el núcleo del motor el modo híbrido **Diorama 2.5D** junto con todo el pipeline de **Iluminación y Post-Procesado** (preparando el terreno para la **Fase 16** y el lanzamiento de la **`Beta 0.7.0`**):

- **🎭 Modo Híbrido `Diorama 2.5D` (Aislado del `2D Clásico` — Fase 15-A):** Selector de estilo visual al crear proyecto (`2D Clásico` cerrado e intacto vs `Diorama 2.5D`), `Gestor Diorama 3D` estilo Base de Datos, cámara inclinada y rotable (`Pitch`, `Yaw 360°`, `FOV`, `Zoom`), **Modelos Base** pintables con tus tilesets 2D (`Base Paint` y `Deco Paint`), importación de **Props 3D** desde **Blockbench / Blender** (`.glb`, `.gltf`, `.obj`) con filtrado pixel-art `Nearest` forzado y control de rugosidad/brillo (`Roughness`), sprites 2D erguidos (*Billboard*) con sombra, silueta automática al quedar tapados y compatibilidad total con Eventos y Mecanismos 3D.
- **✨ Iluminación y Post-Procesado Cinematográfico (Fase 15-B):** Luces puntuales, direccionales y focos conectados al reloj/clima, modo `Interior Cerrado`, *Bloom* HDR selectivo, *Color Grading* / LUTs, viñeta dinámica, distorsión de agua/calor, *Tilt-Shift / Depth of Field*, niebla volumétrica, *God Rays*, presets con 1 clic, escalado abierto **FSR**, soporte **HDR10 / HDR10+** y perfiles de rendimiento.

---

## 🎯 ¿Por qué existe ClockGears Engine?

Ante todo, **ClockGears Engine es una herramienta hecha por y para mí (Kris'ZtS)**. Nace de una necesidad real y muy concreta como desarrollador independiente: construir **mi motor definitivo y principal** para dar vida a todos mis futuros videojuegos bajo ClockGears Studio, agilizando al máximo la producción sin depender de licencias abusivas, suscripciones mensuales ni herramientas ajenas que te obligan a trabajar a contracorriente. En lugar de perder meses reprogramando desde cero un sistema de mapas, eventos, inventarios, combates o interfaces cada vez que nace una nueva idea, este proyecto concentra todo ese esfuerzo en una única base hecha a medida de mi propio flujo de trabajo.

Quien haya intentado crear un RPG o ARPG en pixel art sin programar un motor desde cero conoce de sobra el muro con el que siempre se choca. Durante años, el estándar del mercado ha obligado a los creadores a elegir entre dos extremos frustrantes: o pasar meses escribiendo código para mover un personaje por una pantalla, o conformarse con herramientas tradicionales atrapadas en el pasado que ejecutan tus juegos dentro de un navegador web disfrazado que devora memoria RAM y se ahoga con efectos modernos. **ClockGears Engine rompe de raíz con esa arquitectura:** al estar construido de forma **nativa en C++** sobre OpenGL 3 y Vulkan, el rendimiento deja de ser un obstáculo; tus proyectos corren ligeros, rápidos y fluidos incluso en gráficas integradas modestas.

Además, elimina el **infierno de los complementos externos**: combate por turnos y Action RPG en tiempo real conviviendo en el mismo proyecto, rejillas elegibles de `16`, `32` y `48 px` con colocación libre fuera de casilla, editor visual WYSIWYG de interfaces, redes de vida de NPCs, ecosistemas dinámicos, herramientas modulares con `Paper-Doll Studio` y escenarios **Diorama 2.5D** compatibles con **Blockbench**, todo integrado de fábrica sin escribir código ni depender de parches de terceros.

### 🏆 La meta: `v1.0-Master`

La **versión 1.0** de ClockGears Engine no espera al final de la hoja de ruta: **se alcanza al completar el Arco 2 (Fase 20)** y llevará el nombre de **`v1.0-Master`**.

Con el adelanto del modo **Diorama 2.5D** y el **Post-Procesado** a la Fase 15 (manteniendo el modo **2D Clásico** blindado e intacto para quienes prefieren el pixel art plano tradicional), el cierre del Arco 2 consolidará una herramienta autosuficiente y lista para producción comercial en ambos estilos antes de pasar a las expansiones avanzadas de la Era Post-1.0.

---

## 📥 Descarga

No necesitas instalar nada más. Descarga el ejecutable compilado directamente desde la pestaña de **Releases**:

[![Descargar última versión](https://img.shields.io/badge/📥_Descargar_ClockGears_Engine-GitHub_Releases-d97706?style=for-the-badge)](https://github.com/krisztsa/ClockGears-Engine/releases)

---

## ✨ Qué incluye

| Módulo | Funciones principales |
| :--- | :--- |
| 🗺️ **Mapas 2D y Diorama 2.5D** | Flujo por rejillas (`16`, `32` y `48 px`), colocación libre, autotiles, capas, físicas cenitales/laterales y estilo opcional **Diorama 2.5D** con bloques pintables y modelos de Blockbench/Blender. |
| 🎬 **Eventos y Mecanismos** | Lógica visual 100 % sin código, editor de mecanismos (`.cge_mec`), interacción por clic/toque, ramas, bucles, cámaras dinámicas y control de luces/objetos 3D. |
| 🌍 **Mundo Vivo y Ecosistema** | Red de Vida de NPCs con rutas multi-mapa, outfits, rutinas interrumpibles, bucles temporales, estaciones con tilesets dinámicos, festividades, flora y fauna autónoma. |
| ⚔️ **Combate dual nativo** | **Por turnos** (AGI, 10 elementos, estados, editor de tropas 16:9) y **ARPG en tiempo real** (4/8 direcciones, hitboxes por frame, esquiva, bloqueo, IA con A* y equipo por capas). |
| 🗃️ **Base de datos y Enciclopedias** | Actores, clases, habilidades, objetos, equipo, enemigos, tropas, estados, animaciones, tilesets, flora, fauna, misiones, diario y bestiario progresivo. |
| 🎨 **Identidad y rendimiento** | Forja WYSIWYG de menús/HUDs, iconos pixel art hechos a mano, tema cobre oscuro y ejecución nativa en **C++** sobre OpenGL 3 / Vulkan. |

---

## 🗺️ Hoja de Ruta

El desarrollo avanza en **35 fases** organizadas en **5 arcos**: la **Era 1.0 (Arcos 1–2)** que culmina en **`v1.0-Master`**, y la **Era Post-1.0 (Arcos 3–5)** dedicada a físicas avanzadas, IA visual, cinemáticas, audio adaptativo, mods y multijugador.

**Leyenda:** ✅ Hecha · 🔧 En curso · ⏳ Planeada · 🚀 **Update grande** · 🏆 **Hito Mayor**

| Arco | Fases | Enfoque | Estado |
| :--- | :---: | :--- | :---: |
| **Arco 1** | 1 – 11 | Núcleo del motor, ARPG, Menús WYSIWYG, Magia y Exportación | ✅ Hecha (`11/11`) |
| **Arco 2** | 12 – 20 | 🏆 **`v1.0-Master`** — Mundo Vivo, Diorama 2.5D, Post-Procesado, Combate II y `Plugins?` | 🔧 En curso (`3/9`) |
| **Arco 3** | 21 – 25 | *Post-1.0:* Físicas extendidas, Partículas/Shaders visuales, IA nodal y Óptica avanzada | ⏳ Planeado |
| **Arco 4** | 26 – 30 | *Post-1.0:* UI reactiva, Narrativa nodal, Audio adaptativo, Cinemáticas y Mods | ⏳ Planeado |
| **Arco 5** | 31 – 35 | *Post-1.0:* Multijugador, Tiendas/Consolas y lanzamiento **v2.0 Maestro Relojero** | ⏳ Planeado |

### 🥇 Era 1.0: Camino a `v1.0-Master`

<details>
<summary><b>📂 Ver Arco 1: Núcleo del motor (Fases 1–11) — ✅ Completado (11/11)</b></summary>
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
<summary><b>📂 Ver Arco 2: Mundo Vivo, Diorama 2.5D y lanzamiento 🏆 v1.0-Master (Fases 12–20) — 🔧 En curso (3/9)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **12** | Mecanismos, Eventos y Mapas Multi-Género ✅ | **Mecanismos (`.cge_mec`):** editor visual sin código con composición por piezas (sprites multi-tile, colisiones, áreas, barras, luces, cronómetros), variables propias, Estados, Disparadores y lógica de 2 columnas, integrado en la Fábrica de eventos.<br>**Eventos avanzados e interacción directa:** activación por **clic, toque y puntero sobre la pantalla** (recolección, minería, botones en el mundo y apuntado con cursor) · ramas anidadas, bucles, etiquetas, saltos y comentarios · copiar, pegar y buscar comandos · seguidores del grupo · control avanzado de cámara y scroll.<br>**Mapas y físicas 2D:** soporte nativo tanto para vista cenital como para **vista lateral, plataformas y exploración interconectada (*metroidvania*)** con gravedad, salto, doble salto, salto en pared, *coyote time* y transiciones entre salas · autotiles A1–A4, regiones, capas y exportación de mapas. |
| **13** | Inventario, Crafteo, Cultivos, Economía y Tiempo ✅ | **Economía y Comercio:** editor visual de tiendas con stock limitado/renovable, descuentos por reputación o eventos, compra/venta con fluctuación de precios, monedas múltiples (oro, gemas, fichas, trueque) y cofres/bancos de almacenamiento.<br>**Inventario Avanzado:** gestión por peso, volumen o ranuras limitadas con penalizaciones configurables, categorías personalizables, objetos clave irrompibles, pilas máximas, ordenación automática y filtros rápidos.<br>**Crafteo y Recetas:** sistema de recetas desbloqueables, ingredientes múltiples, subproductos, calidad de resultado (normal/superior/maestro), estaciones de trabajo requeridas (yunque, mesa de alquimia, fogata) y tiempos de fabricación.<br>**Terreno y Agricultura:** arado de tierra, siembra por estación, riego manual o automático, fertilizantes, fases visuales de crecimiento día a día, marchitado, herramientas con consumo de energía/resistencia y recolección por botón de acción o clic/toque directo.<br>**Sistema de Tiempo Base:** reloj interno configurable (tiempo real escalado o por acciones), ciclo de día y noche, calendario con días de la semana y meses, estaciones del año y clima dinámico por mapa (sol, lluvia, tormenta, nieve, niebla) con efectos jugables. |
| **14** | 🚀 Misiones, Flora, Fauna, Ecosistemas y Vida NPC ✅ | **Flora, Fauna Viva y Ecosistemas (14-D):** nodos de recursos (árboles, vetas minerales, plantas, pesca) con ciclos de crecimiento y regeneración por fases y fotoperiodo sincronizados con días, clima y estaciones · fauna autónoma construida sobre la IA de la Fase 9B (búsqueda de ruta A\*, 4/8 direcciones, zonas de detección, hitboxes y animaciones por acción: dormir/hibernar, comer/beber, cazar, huir, patrullar, manadas y rastreo) · clasificación biológica y ecológica por etiquetas combinables.<br>**Estaciones, Festividades y Estado del Mundo (14-D):** estaciones del año (`Primavera`, `Verano`, `Otoño`, `Invierno`) integradas con el reloj global y compatibles con el sistema de `Bucle` · cambio dinámico de tileset por estación o comando sin duplicar mapas · festividades locales por mapa con prioridad sobre las rutinas diarias de NPCs.<br>**Vida NPC, Rutas Visuales y Bucle Temporal (14-C):** editor independiente de `NPCs` con sistema de apariencias (*outfits*), trazador visual de rutas multi-mapa sobre el mapa, jerarquía semántica de rutinas con interrupciones en tiempo real, simulación *off-screen*, *Smart Objects* (sillas, camas, fogatas, mostradores), afinidad/amistad/romance y pestaña `Bucle` en `Base de Datos → Sistema`.<br>**Seguimiento, Enciclopedias y Forja de Interfaces (14-A · 14-B):** gestor de misiones con rastreador HUD, diario de viaje, bestiario progresivo con siluetas (`???`), enciclopedia, marcadores en mapa y pantallas editables en Forja de Interfaces con renderizado 1:1 en `F5`. |
| **15** | ✨ **Diorama 2.5D, Iluminación y Post-Procesado (`Beta 0.7.0` — Parte 1)** 🔧 | **15-A · Modo Híbrido Diorama 2.5D (Aislado del 2D Clásico):** selector de estilo visual al crear proyecto (`2D Clásico` congelado e intacto vs `Diorama 2.5D`) · `Gestor Diorama 3D` estilo Base de Datos (Cámara con `Pitch`, `Yaw 360°`, `FOV`, `Zoom` y silueta automática al quedar tapado) y alternador de barra de herramientas (`Clásica | 3D`) · **Modelos Base** pintables con tilesets 2D (`Base Paint` y `Deco Paint`: cubo, cubo curvo, rampa, cilindro, hexágono, valla, escalera y `.glb`/`.obj`) · **Props 3D** de **Blockbench / Blender** (`.glb`, `.gltf`, `.obj`) con filtrado pixel-art `Nearest` forzado, control de rugosidad/brillo (`Roughness`) y registro de objetos guardados con miniatura en vivo · sprites 2D erguidos (`Billboard` fijo, en eje Y o completo) con sombra, balanceo con viento y compatibilidad total con Eventos y Mecanismos 3D.<br>**15-B · Iluminación y Post-Procesado Cinematográfico:** luces puntuales, direccionales y focos conectados al reloj/clima de la Fase 13 + modo `Interior Cerrado` · pila de efectos configurables sin shaders: *Bloom* HDR selectivo, *Color Grading* / LUTs, viñeta dinámica, distorsión de agua/calor, *Tilt-Shift / Depth of Field*, niebla volumétrica, *God Rays* y presets de escena con 1 clic · integración de escalado abierto **FSR**, soporte **HDR10 / HDR10+** y perfiles de rendimiento (`Ligero` / `Equilibrado` / `Alto`). |
| **16** | Progresión, Clases y Construcción (`Beta 0.7.0` — Parte 2) ⏳ | **Clases y Desarrollo:** sistema de clases, subclases y multiclase con cambio libre o en gremios · árboles de habilidades visuales con nodos de requisitos, ramas excluyentes y mejoras pasivas/activas · curvas de EXP personalizables por clase o personaje · ascensos, promociones y desbloqueo de rangos.<br>**Equipamiento Modular:** slots de equipo totalmente configurables por proyecto (armas, armaduras, accesorios, amuletos, herramientas), requisitos de clase/nivel y bonificaciones condicionales.<br>**Progresión de Exploración:** desbloqueo de habilidades de movilidad y herramientas clave (doble salto, dash, gancho, romper rocas, nadar, encoger) integradas con el mapa para diseño *Metroidvania* y mundos interconectados.<br>**Construcción en el Mapa (2D y Diorama 2.5D):** colocación libre o en cuadrícula de estructuras, muebles, bloques, estaciones de trabajo, cercas, caminos, trampas y defensas directamente en partida · modo de edición/demolición, consumo de materiales y automatización básica (aspersores, recolectores, generadores). |
| **17** | Combate Profundo, Jefes y Animaciones II ⏳ | **Animaciones y Arte Versátil:** soporte nativo tanto para **pixel art estricto** como para **gráficos HD / no-pixel-art** (sprites de alta resolución, escalado limpio sin artefactos y animación esquelética 2D) · editor de línea de tiempo con duración individual por fotograma, *triggers* exactos de golpe/daño/invencibilidad/muerte, sonidos, partículas y flashes por frame.<br>**Combate Multi-Estilo:** editor de fórmulas matemáticas con validación en vivo y variables personalizadas · críticos, evasión, precisión, costes múltiples (MP/TP/HP/objetos), tiempos de recarga (*cooldowns*), pasivas reactivas, habilidades encadenadas, invocaciones, contraataques y cobertura de aliados.<br>**Acción Rápida (ARPG):** esquive/*dash* con fotogramas de invencibilidad (*i-frames*), gestión de estamina, combos encadenados con ventanas de cancelación, proyectiles con físicas y cajas de impacto (*hitboxes/hurtboxes*) precisas.<br>**Cacería de Jefes Complejos:** jefes multifase con cambios de patrón y escenario, **partes rompibles** con salud y debilidades elementales/físicas independientes, colocación de trampas, aturdimiento y obtención de materiales exclusivos al romper partes.<br>**Combate Alternativo y Narrativo:** soporte nativo para **caja de esquive (*bullet-hell*)** con patrones de proyectiles configurables y opciones de resolución pacífica (actuar, inspeccionar, negociar, perdonar y seguimiento de rutas morales). |
| **18** | 🚀 **Cronómetro Update** ⏳ | **Sistemas de Turno Seleccionables:** alternancia nativa por proyecto entre combate por turnos clásico, **ATB** (Active Time Battle con modo activo o espera) y **CTB / Ticks** (turnos dinámicos por velocidad y peso de habilidad) · barra/cola visual de orden de turnos con vista previa de retrasos o adelantos.<br>**Automatización y Balance:** modo auto-batalla con tácticas configurables por personaje (ofensivo, curación, ahorrar MP) · **simulador integrado de batallas** para correr cientos de combates automáticos, detectar desequilibrios y generar gráficas de curvas de dificultad.<br>**Roguelike y Generación Procedural:** generador modular de salas, pasillos y mazmorras con reglas de conexión, biomas y semillas reproducibles · sistemas de oleadas configurables · selección de mejoras/bendiciones al limpiar salas y **meta-progresión** persistente entre partidas (*runs*). |
| **19** | 🚀 **¿Plugins? y Automatización** ⏳ | **Todo lo que normalmente exige decenas de complementos externos, integrado de forma nativa:**<br>**• Automatización del Editor:** presets instantáneos de movimiento (2, 4, 6 y 8 direcciones + plataforma), generación de puertas, cofres, interruptores y teletransportes en un clic, plantillas de eventos comunes reutilizables y auto-conexión de controles (teclado, ratón, mando y táctil).<br>**• Exploración y Mapa:** sonidos de pisadas dinámicos según el terreno, huellas, polvo y salpicaduras · niebla de guerra (*Fog of War*) · minimapa dinámico y brújula · colisión por píxeles opcional · puzles listos para usar (empujar bloques, interruptores de peso, trepar, nadar) · globos de diálogo flotantes sobre NPCs, indicadores contextuales de interacción, reflejos en agua/espejos, viaje rápido (*Fast Travel*) y sistema de vehículos/monturas.<br>**• Combate Cinemático:** editor visual de secuencias de acción, cámara dinámica en batalla con zoom y paneo automático, transiciones de combate personalizables, sistema de **Ruptura y Escudos (*Break Shield*)**, barra de Límite/Overdrive, ataques combinados entre aliados, vista previa de daño antes de atacar, cambio de personajes en mitad del combate, robo y aprendizaje de habilidades enemigas (*Blue Magic*) y terrenos de batalla con efectos pasivos.<br>**• Equipo Especial y Extras:** reliquias/artefactos que alteran reglas del juego, ranuras de gemas/runas (*Sockets*), durabilidad y reparación, sistema de forja y mejora (`+1`, `+2`...), bonificaciones por sets de armadura, maestría por uso de armas y tablas de botín ponderadas · voces de texto por personaje, animación de letras (onda, temblor, arcoíris) y *Word Wrap* automático, elecciones con temporizador, minijuegos integrados (pesca, ganzúas, QTEs), reputación/facciones, notificaciones emergentes (*toasts*) y galería de arte / reproductor musical (*Jukebox*). |
| **20** | 🏆 **Crónicas Update (`v1.0-Master`)** ⏳ | **Sistemas Meta y Rejugabilidad:** sistema interno de **logros y trofeos** con notificaciones · modo ***New Game+*** con reglas configurables de qué se hereda y selector de capítulos.<br>**Scripting Opcional (GDScript Avanzado):** soporte **100 % opcional de GDScript** para llevar mecánicas, físicas o sistemas a medida a precisión extrema sin afectar el flujo visual · comando **`Ejecutar código (GDScript)`** integrable en cualquier evento o mecanismo con editor embebido y resaltado de sintaxis · sección opcional de **Scripts Globales** para definir funciones reutilizables desde todo el proyecto · API oficial estable **`CG`** (`CG.player`, `CG.map`, `CG.vars`, `CG.inventory`, `CG.currency`, `CG.open_shop`, `CG.craft`) desacoplada de las tripas internas del motor · aislamiento seguro de errores en `F5` con reportes claros por línea para que un script defectuoso nunca tumbe el editor.<br>**Plantillas de Inicio 1-Clic:** proyectos base jugables y listos para modificar por género (JRPG clásico, ARPG, Metroidvania, Granja/Simulador de vida y Terror/Aventura, tanto en `2D Clásico` como en `Diorama 2.5D`) demostrando todo el potencial del motor.<br>**Cierre y Congelación `v1.0-Master`:** perfilador integrado de rendimiento (FPS, memoria, tiempo de eventos y renderizado), auditoría y optimización final, empaquetado y exportación definitiva pulida, y **congelación estable de la versión 1.0 definitiva** antes de pasar a las expansiones de la Era Post-1.0. |

</details>

### 🌌 Era Post-1.0: Expansiones Avanzadas y Ecosistema (Fases 21–35)

<details>
<summary><b>📂 Ver Arco 3: Físicas extendidas, Shaders visuales, IA nodal y Óptica avanzada (Fases 21–25)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **21** | Físicas 2D/2.5D extendidas | Cuerpos rígidos avanzados · cuerdas, cadenas y resortes · terrenos/bloques destructibles · fluidos interactivos. |
| **22** | Partículas con física y Editor Visual de Shaders | Colisión real de partículas con el escenario · sub-emisores y estelas · grafo de nodos sin código para materiales reactivos (agua, disolución, contornos y shaders por entidad). |
| **23** | IA visual de enemigos y jefes | Árboles de comportamiento y máquinas de estados sin código · *pathfinding* 2D/2.5D con saltos, rampas y desniveles · patrones de fases para jefes. |
| **24** | Óptica avanzada, Lightmaps y Modo Foto | Horneado de *lightmaps* ligeros para Diorama 2.5D · reflejos planares en agua coherentes con día/noche · modo foto con cámara libre, captura y grabación integrada. |
| **25** | 🚀 **Péndulo Update** | *Streaming* continuo de mapas grandes sin pantallas de carga · clima extremo dinámico · proyecto *showcase* de mundo abierto en Diorama 2.5D. |

</details>

<details>
<summary><b>📂 Ver Arco 4: UX Pro, Narrativa nodal, Audio adaptativo y Mods (Fases 26–30)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **26** | UI reactiva y Modo Zen | Evolución de la Forja WYSIWYG con *data-binding* directo a cualquier variable del motor · paneles acoplables, perfiles de layout guardables y Modo Zen de mapeo. |
| **27** | Narrativa nodal y Localización | Editor visual de conversaciones ramificadas por nodos · accesorios de daltonismo y escalado de fuentes · gestor de idiomas (CSV/JSON) con cambio en vivo. |
| **28** | Audio profesional adaptativo | Música dinámica por capas (exploración/combate) · bucles con *crossfade* · sonido posicional 2D/2.5D · *reverb* y *ducking*. |
| **29** | 🚀 **Telón Update** | Editor de cinemáticas con línea de tiempo multipista (cámara, animaciones, diálogo, partículas, audio) y exportación directa a vídeo. |
| **30** | Ecosistema de Mods y Plugins del Editor | Soporte nativo de paquetes de mods (`.cge_mod`) para los juegos creados y extensiones personalizadas para el editor. |

</details>

<details>
<summary><b>📂 Ver Arco 5: Multijugador, Plataformas y Lanzamiento v2.0 (Fases 31–35)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **31** | Multijugador local y en red | Cooperativo local y pantalla dividida · sincronización de entidades y eventos en red · lobbies y chat opcional. |
| **32** | Tiendas, plataformas y consolas | Integración con Steam (logros, Workshop, guardado en la nube) e itch.io · exportación nativa para macOS y paquete base de preparación para consolas. |
| **33** | Auditoría de rendimiento y calidad | Suite automatizada de regresión · *culling* y *batching* avanzado · manual técnico completo. |
| **34** | Beta pública (de la 2.0) y pulido final | Pruebas abiertas de estabilidad, corrección de bordes y optimización final multiplataforma. |
| **35** | 🏆 **Maestro Relojero 2.0 Update** | API final congelada · proyecto *showcase* multi-género 2D/2.5D · lanzamiento oficial de la era completa. |

</details>

---

## 🛠️ Cómo compilar

<div align="center">

# ⚙️ ClockGears Engine

**Motor de videojuegos 2D y Diorama 2.5D — Gratuito, nativo en C++ y sin regalías.**

[![Última versión](https://img.shields.io/github/v/release/krisztsa/ClockGears-Engine?include_prereleases&label=Versión&color=d97706)](https://github.com/krisztsa/ClockGears-Engine/releases)
[![Descargas](https://img.shields.io/github/downloads/krisztsa/ClockGears-Engine/total?label=Descargas&color=b45309)](https://github.com/krisztsa/ClockGears-Engine/releases)
[![Precio](https://img.shields.io/badge/Precio-100%25%20Gratuito-16a34a)](https://github.com/krisztsa/ClockGears-Engine/releases)
[![Base](https://img.shields.io/badge/Base-C%2B%2B%20%2F%20Godot%20Fork-478cbf)](https://godotengine.org)
[![Meta 1.0](https://img.shields.io/badge/Meta%201.0-v1.0--Master%20(Arco%202)-ea580c)](#-la-meta-v10-master)
[![Progreso](https://img.shields.io/badge/Progreso-Fase%2014%20%2F%2035-c2410c)](#-hoja-de-ruta)
[![YouTube](https://img.shields.io/badge/YouTube-@KrisZtS-dc2626?logo=youtube&logoColor=white)](https://www.youtube.com/@KrisZtS)

<br>

[📥 Descargar](#-descarga) • [🎯 Propósito y v1.0](#-por-qué-existe-clockgears-engine) • [✨ Qué incluye](#-qué-incluye) • [🗺️ Hoja de Ruta](#-hoja-de-ruta) • [🛠️ Compilar](#️-cómo-compilar) • [📜 Licencia](#-licencia)

</div>

---

> [!WARNING]
> **AVISO SOBRE GRATUIDAD Y ESTAFAS:** ClockGears Engine es **completamente gratuito**. Se creó para que cualquiera pueda desarrollar videojuegos sin pagar licencias ni suscripciones. Solo existe una opción voluntaria de donaciones fuera del programa. **Si alguien te cobró por este motor, has sido estafado.** La única vía oficial de descarga es este repositorio de GitHub.

## 📖 ¿Qué es ClockGears Engine?

**ClockGears Engine** es un motor de videojuegos **2D y Diorama 2.5D multi-género** construido en **C++** modificando directamente el código fuente de Godot Engine. Combina la inmediatez de un editor visual moderno con el rendimiento nativo de un motor profesional, pensado para que puedas diseñar, probar y publicar un videojuego completo **sin programar sistemas desde cero y sin pagar licencias ni regalías**.

Aunque nació con bases sólidas para RPG y Action RPG, **ClockGears Engine** permite abarcar desde aventuras cenitales, *roguelikes*, simuladores de vida/granja y mundos vivos con rutinas de NPCs, hasta plataformas, *metroidvanias*, cacería de jefes complejos o escenarios híbridos **Diorama 2.5D** con modelos de **Blockbench / Blender** y sprites pixel-art —todo integrado en un único programa para **Windows y Android**.

- **Estado actual (`Beta 0.6.5` — Fase 14 Completa):** Completamente funcional para crear, probar (`F5`) y exportar juegos de principio a fin en Windows (`.exe`) y Android (`.apk`) con su formato nativo (`.cge` / `.cgs`), editor de mecanismos (`.cge_mec`), eventos avanzados, sistemas de economía/tiempo/clima, simulación de vida de NPCs, flora/fauna autónoma y su propio editor móvil (`CGE Android`).

---

## ✅ Ya Disponible en `Beta 0.6.5` (Fases 1–14 Completas)

### ⚙️ 1. Sistema de Mecanismos (`.cge_mec`) y Eventos Avanzados (Fase 12)
- **Mecanismos Reutilizables:** Editor visual dedicado para crear entidades multi-tile complejas (calderas, trampas, cofres animados, estructuras interactivas o jefes) con piezas anidadas, clips de animación propios, variables locales, Estados, Disparadores y hoja lógica de 2 columnas (`SI` | `HACER`).
- **Interacción Directa y Flujo Pro:** Disparadores por clic, toque y puntero (`Hover`, rango por tiles, `Mirar hacia el puntero`), ramas anidadas, bucles, etiquetas, copiar/pegar bloques, seguidores del grupo y físicas nativas tanto cenitales como laterales (*plataformas / metroidvania*).

### 🎒 2. Economía, Crafteo, Agricultura y Tiempo Dinámico (Fase 13)
- **Economía e Inventario:** Tiendas con stock y precios dinámicos, monedas múltiples, bancos/cofres, inventario por peso/volumen/ranuras y sistema de recetas con estaciones de trabajo y calidades de resultado.
- **Agricultura y Clima:** Arado, siembra por estación, riego, fases de crecimiento, reloj interno configurable, ciclo día/noche, calendario y clima dinámico (`Despejado`, `Lluvia`, `Tormenta`, `Nieve`, `Niebla`).

### 🌍 3. Mundo Vivo, Red de Vida NPC y Enciclopedias (Fase 14)
- **Vida NPC y Bucle Temporal:** Editor dedicado de `NPCs` con múltiples apariencias (*outfits*), trazador visual de rutas multi-mapa sobre el lienzo, jerarquía semántica de rutinas con interrupciones en tiempo real, simulación *off-screen*, *Smart Objects* (sillas, camas, fogatas, mostradores), afinidad/vínculos y sistema de **bucles temporales de varios días**.
- **Ecosistema Dinámico:** Estaciones del año (`Primavera`, `Verano`, `Otoño`, `Invierno`) con cambio automático de tileset sin duplicar mapas, festividades locales, flora regenerativa sincronizada con el reloj/clima y fauna autónoma con etiquetas biológicas e IA de patrulla, pastoreo, caza y huida.
- **Seguimiento y Forja de Interfaces:** Gestor de misiones con rastreador HUD, diario de viaje, bestiario progresivo con siluetas (`???`), enciclopedia y pantallas editables en la Forja WYSIWYG con renderizado 1:1 en `F5`.

---

## 🚧 En Estado de Implementación: Fase 15 (`Beta 0.7.0` en camino)

Actualmente hemos dado el salto a la **Fase 15**, adelantando e integrando en el núcleo del motor el modo híbrido **Diorama 2.5D** junto con todo el pipeline de **Iluminación y Post-Procesado** (preparando el terreno para la **Fase 16** y el lanzamiento de la **`Beta 0.7.0`**):

- **🎭 Modo Híbrido `Diorama 2.5D` (Aislado del `2D Clásico` — Fase 15-A):** Selector de estilo visual al crear proyecto (`2D Clásico` cerrado e intacto vs `Diorama 2.5D`), `Gestor Diorama 3D` estilo Base de Datos, cámara inclinada y rotable (`Pitch`, `Yaw 360°`, `FOV`, `Zoom`), **Modelos Base** pintables con tus tilesets 2D (`Base Paint` y `Deco Paint`), importación de **Props 3D** desde **Blockbench / Blender** (`.glb`, `.gltf`, `.obj`) con filtrado pixel-art `Nearest` forzado y control de rugosidad/brillo (`Roughness`), sprites 2D erguidos (*Billboard*) con sombra, silueta automática al quedar tapados y compatibilidad total con Eventos y Mecanismos 3D.
- **✨ Iluminación y Post-Procesado Cinematográfico (Fase 15-B):** Luces puntuales, direccionales y focos conectados al reloj/clima, modo `Interior Cerrado`, *Bloom* HDR selectivo, *Color Grading* / LUTs, viñeta dinámica, distorsión de agua/calor, *Tilt-Shift / Depth of Field*, niebla volumétrica, *God Rays*, presets con 1 clic, escalado abierto **FSR**, soporte **HDR10 / HDR10+** y perfiles de rendimiento.

---

## 🎯 ¿Por qué existe ClockGears Engine?

Ante todo, **ClockGears Engine es una herramienta hecha por y para mí (Kris'ZtS)**. Nace de una necesidad real y muy concreta como desarrollador independiente: construir **mi motor definitivo y principal** para dar vida a todos mis futuros videojuegos bajo ClockGears Studio, agilizando al máximo la producción sin depender de licencias abusivas, suscripciones mensuales ni herramientas ajenas que te obligan a trabajar a contracorriente. En lugar de perder meses reprogramando desde cero un sistema de mapas, eventos, inventarios, combates o interfaces cada vez que nace una nueva idea, este proyecto concentra todo ese esfuerzo en una única base hecha a medida de mi propio flujo de trabajo.

Quien haya intentado crear un RPG o ARPG en pixel art sin programar un motor desde cero conoce de sobra el muro con el que siempre se choca. Durante años, el estándar del mercado ha obligado a los creadores a elegir entre dos extremos frustrantes: o pasar meses escribiendo código para mover un personaje por una pantalla, o conformarse con herramientas tradicionales atrapadas en el pasado que ejecutan tus juegos dentro de un navegador web disfrazado que devora memoria RAM y se ahoga con efectos modernos. **ClockGears Engine rompe de raíz con esa arquitectura:** al estar construido de forma **nativa en C++** sobre OpenGL 3 y Vulkan, el rendimiento deja de ser un obstáculo; tus proyectos corren ligeros, rápidos y fluidos incluso en gráficas integradas modestas.

Además, elimina el **infierno de los complementos externos**: combate por turnos y Action RPG en tiempo real conviviendo en el mismo proyecto, rejillas elegibles de `16`, `32` y `48 px` con colocación libre fuera de casilla, editor visual WYSIWYG de interfaces, redes de vida de NPCs, ecosistemas dinámicos y escenarios **Diorama 2.5D** compatibles con **Blockbench**, todo integrado de fábrica sin escribir código ni depender de parches de terceros.

### 🏆 La meta: `v1.0-Master`

La **versión 1.0** de ClockGears Engine no espera al final de la hoja de ruta: **se alcanza al completar el Arco 2 (Fase 20)** y llevará el nombre de **`v1.0-Master`**.

Con el adelanto del modo **Diorama 2.5D** y el **Post-Procesado** a la Fase 15 (manteniendo el modo **2D Clásico** blindado e intacto para quienes prefieren el pixel art plano tradicional), el cierre del Arco 2 consolidará una herramienta autosuficiente y lista para producción comercial en ambos estilos antes de pasar a las expansiones avanzadas de la Era Post-1.0.

---

## 📥 Descarga

No necesitas instalar nada más. Descarga el ejecutable compilado directamente desde la pestaña de **Releases**:

[![Descargar última versión](https://img.shields.io/badge/📥_Descargar_ClockGears_Engine-GitHub_Releases-d97706?style=for-the-badge)](https://github.com/krisztsa/ClockGears-Engine/releases)

---

## ✨ Qué incluye

| Módulo | Funciones principales |
| :--- | :--- |
| 🗺️ **Mapas 2D y Diorama 2.5D** | Flujo por rejillas (`16`, `32` y `48 px`), colocación libre, autotiles, capas, físicas cenitales/laterales y estilo opcional **Diorama 2.5D** con bloques pintables y modelos de Blockbench/Blender. |
| 🎬 **Eventos y Mecanismos** | Lógica visual 100 % sin código, editor de mecanismos (`.cge_mec`), interacción por clic/toque, ramas, bucles, cámaras dinámicas y control de luces/objetos 3D. |
| 🌍 **Mundo Vivo y Ecosistema** | Red de Vida de NPCs con rutas multi-mapa, outfits, rutinas interrumpibles, bucles temporales, estaciones con tilesets dinámicos, festividades, flora y fauna autónoma. |
| ⚔️ **Combate dual nativo** | **Por turnos** (AGI, 10 elementos, estados, editor de tropas 16:9) y **ARPG en tiempo real** (4/8 direcciones, hitboxes por frame, esquiva, bloqueo, IA con A* y equipo por capas). |
| 🗃️ **Base de datos y Enciclopedias** | Actores, clases, habilidades, objetos, equipo, enemigos, tropas, estados, animaciones, tilesets, flora, fauna, misiones, diario y bestiario progresivo. |
| 🎨 **Identidad y rendimiento** | Forja WYSIWYG de menús/HUDs, iconos pixel art hechos a mano, tema cobre oscuro y ejecución nativa en **C++** sobre OpenGL 3 / Vulkan. |

---

## 🗺️ Hoja de Ruta

El desarrollo avanza en **35 fases** organizadas en **5 arcos**: la **Era 1.0 (Arcos 1–2)** que culmina en **`v1.0-Master`**, y la **Era Post-1.0 (Arcos 3–5)** dedicada a físicas avanzadas, IA visual, cinemáticas, audio adaptativo, mods y multijugador.

**Leyenda:** ✅ Hecha · 🔧 En curso · ⏳ Planeada · 🚀 **Update grande** · 🏆 **Hito Mayor**

| Arco | Fases | Enfoque | Estado |
| :--- | :---: | :--- | :---: |
| **Arco 1** | 1 – 11 | Núcleo del motor, ARPG, Menús WYSIWYG, Magia y Exportación | ✅ Hecha (`11/11`) |
| **Arco 2** | 12 – 20 | 🏆 **`v1.0-Master`** — Mundo Vivo, Diorama 2.5D, Post-Procesado, Combate II y `Plugins?` | 🔧 En curso (`3/9`) |
| **Arco 3** | 21 – 25 | *Post-1.0:* Físicas extendidas, Partículas/Shaders visuales, IA nodal y Óptica avanzada | ⏳ Planeado |
| **Arco 4** | 26 – 30 | *Post-1.0:* UI reactiva, Narrativa nodal, Audio adaptativo, Cinemáticas y Mods | ⏳ Planeado |
| **Arco 5** | 31 – 35 | *Post-1.0:* Multijugador, Tiendas/Consolas y lanzamiento **v2.0 Maestro Relojero** | ⏳ Planeado |

### 🥇 Era 1.0: Camino a `v1.0-Master`

<details>
<summary><b>📂 Ver Arco 1: Núcleo del motor (Fases 1–11) — ✅ Completado (11/11)</b></summary>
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
<summary><b>📂 Ver Arco 2: Mundo Vivo, Diorama 2.5D y lanzamiento 🏆 v1.0-Master (Fases 12–20) — 🔧 En curso (3/9)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **12** | Mecanismos, Eventos y Mapas Multi-Género ✅ | **Mecanismos (`.cge_mec`):** editor visual sin código con composición por piezas (sprites multi-tile, colisiones, áreas, barras, luces, cronómetros), variables propias, Estados, Disparadores y lógica de 2 columnas, integrado en la Fábrica de eventos.<br>**Eventos avanzados e interacción directa:** activación por **clic, toque y puntero sobre la pantalla** (recolección, minería, botones en el mundo y apuntado con cursor) · ramas anidadas, bucles, etiquetas, saltos y comentarios · copiar, pegar y buscar comandos · seguidores del grupo · control avanzado de cámara y scroll.<br>**Mapas y físicas 2D:** soporte nativo tanto para vista cenital como para **vista lateral, plataformas y exploración interconectada (*metroidvania*)** con gravedad, salto, doble salto, salto en pared, *coyote time* y transiciones entre salas · autotiles A1–A4, regiones, capas y exportación de mapas. |
| **13** | Inventario, Crafteo, Cultivos, Economía y Tiempo ✅ | **Economía y Comercio:** editor visual de tiendas con stock limitado/renovable, descuentos por reputación o eventos, compra/venta con fluctuación de precios, monedas múltiples (oro, gemas, fichas, trueque) y cofres/bancos de almacenamiento.<br>**Inventario Avanzado:** gestión por peso, volumen o ranuras limitadas con penalizaciones configurables, categorías personalizables, objetos clave irrompibles, pilas máximas, ordenación automática y filtros rápidos.<br>**Crafteo y Recetas:** sistema de recetas desbloqueables, ingredientes múltiples, subproductos, calidad de resultado (normal/superior/maestro), estaciones de trabajo requeridas (yunque, mesa de alquimia, fogata) y tiempos de fabricación.<br>**Terreno y Agricultura:** arado de tierra, siembra por estación, riego manual o automático, fertilizantes, fases visuales de crecimiento día a día, marchitado, herramientas con consumo de energía/resistencia y recolección por botón de acción o clic/toque directo.<br>**Sistema de Tiempo Base:** reloj interno configurable (tiempo real escalado o por acciones), ciclo de día y noche, calendario con días de la semana y meses, estaciones del año y clima dinámico por mapa (sol, lluvia, tormenta, nieve, niebla) con efectos jugables. |
| **14** | 🚀 Misiones, Flora, Fauna, Ecosistemas y Vida NPC ✅ | **Flora, Fauna Viva y Ecosistemas (14-D):** nodos de recursos (árboles, vetas minerales, plantas, pesca) con ciclos de crecimiento y regeneración por fases y fotoperiodo sincronizados con días, clima y estaciones · fauna autónoma construida sobre la IA de la Fase 9B (búsqueda de ruta A\*, 4/8 direcciones, zonas de detección, hitboxes y animaciones por acción: dormir/hibernar, comer/beber, cazar, huir, patrullar, manadas y rastreo) · clasificación biológica y ecológica por etiquetas combinables.<br>**Estaciones, Festividades y Estado del Mundo (14-D):** estaciones del año (`Primavera`, `Verano`, `Otoño`, `Invierno`) integradas con el reloj global y compatibles con el sistema de `Bucle` · cambio dinámico de tileset por estación o comando sin duplicar mapas · festividades locales por mapa con prioridad sobre las rutinas diarias de NPCs.<br>**Vida NPC, Rutas Visuales y Bucle Temporal (14-C):** editor independiente de `NPCs` con sistema de apariencias (*outfits*), trazador visual de rutas multi-mapa sobre el mapa, jerarquía semántica de rutinas con interrupciones en tiempo real, simulación *off-screen*, *Smart Objects* (sillas, camas, fogatas, mostradores), afinidad/amistad/romance y pestaña `Bucle` en `Base de Datos → Sistema`.<br>**Seguimiento, Enciclopedias y Forja de Interfaces (14-A · 14-B):** gestor de misiones con rastreador HUD, diario de viaje, bestiario progresivo con siluetas (`???`), enciclopedia, marcadores en mapa y pantallas editables en Forja de Interfaces con renderizado 1:1 en `F5`. |
| **15** | ✨ **Diorama 2.5D, Iluminación y Post-Procesado (`Beta 0.7.0` — Parte 1)** 🔧 | **15-A · Modo Híbrido Diorama 2.5D (Aislado del 2D Clásico):** selector de estilo visual al crear proyecto (`2D Clásico` congelado e intacto vs `Diorama 2.5D`) · `Gestor Diorama 3D` estilo Base de Datos (Cámara con `Pitch`, `Yaw 360°`, `FOV`, `Zoom` y silueta automática al quedar tapado) y alternador de barra de herramientas (`Clásica | 3D`) · **Modelos Base** pintables con tilesets 2D (`Base Paint` y `Deco Paint`: cubo, cubo curvo, rampa, cilindro, hexágono, valla, escalera y `.glb`/`.obj`) · **Props 3D** de **Blockbench / Blender** (`.glb`, `.gltf`, `.obj`) con filtrado pixel-art `Nearest` forzado, control de rugosidad/brillo (`Roughness`) y registro de objetos guardados con miniatura en vivo · sprites 2D erguidos (`Billboard` fijo, en eje Y o completo) con sombra, balanceo con viento y compatibilidad total con Eventos y Mecanismos 3D.<br>**15-B · Iluminación y Post-Procesado Cinematográfico:** luces puntuales, direccionales y focos conectados al reloj/clima de la Fase 13 + modo `Interior Cerrado` · pila de efectos configurables sin shaders: *Bloom* HDR selectivo, *Color Grading* / LUTs, viñeta dinámica, distorsión de agua/calor, *Tilt-Shift / Depth of Field*, niebla volumétrica, *God Rays* y presets de escena con 1 clic · integración de escalado abierto **FSR**, soporte **HDR10 / HDR10+** y perfiles de rendimiento (`Ligero` / `Equilibrado` / `Alto`). |
| **16** | Progresión, Clases y Construcción (`Beta 0.7.0` — Parte 2) ⏳ | **Clases y Desarrollo:** sistema de clases, subclases y multiclase con cambio libre o en gremios · árboles de habilidades visuales con nodos de requisitos, ramas excluyentes y mejoras pasivas/activas · curvas de EXP personalizables por clase o personaje · ascensos, promociones y desbloqueo de rangos.<br>**Equipamiento Modular:** slots de equipo totalmente configurables por proyecto (armas, armaduras, accesorios, amuletos, herramientas), requisitos de clase/nivel y bonificaciones condicionales.<br>**Progresión de Exploración:** desbloqueo de habilidades de movilidad y herramientas clave (doble salto, dash, gancho, romper rocas, nadar, encoger) integradas con el mapa para diseño *Metroidvania* y mundos interconectados.<br>**Construcción en el Mapa (2D y Diorama 2.5D):** colocación libre o en cuadrícula de estructuras, muebles, bloques, estaciones de trabajo, cercas, caminos, trampas y defensas directamente en partida · modo de edición/demolición, consumo de materiales y automatización básica (aspersores, recolectores, generadores). |
| **17** | Combate Profundo, Jefes y Animaciones II ⏳ | **Animaciones y Arte Versátil:** soporte nativo tanto para **pixel art estricto** como para **gráficos HD / no-pixel-art** (sprites de alta resolución, escalado limpio sin artefactos y animación esquelética 2D) · editor de línea de tiempo con duración individual por fotograma, *triggers* exactos de golpe/daño/invencibilidad/muerte, sonidos, partículas y flashes por frame.<br>**Combate Multi-Estilo:** editor de fórmulas matemáticas con validación en vivo y variables personalizadas · críticos, evasión, precisión, costes múltiples (MP/TP/HP/objetos), tiempos de recarga (*cooldowns*), pasivas reactivas, habilidades encadenadas, invocaciones, contraataques y cobertura de aliados.<br>**Acción Rápida (ARPG):** esquive/*dash* con fotogramas de invencibilidad (*i-frames*), gestión de estamina, combos encadenados con ventanas de cancelación, proyectiles con físicas y cajas de impacto (*hitboxes/hurtboxes*) precisas.<br>**Cacería de Jefes Complejos:** jefes multifase con cambios de patrón y escenario, **partes rompibles** con salud y debilidades elementales/físicas independientes, colocación de trampas, aturdimiento y obtención de materiales exclusivos al romper partes.<br>**Combate Alternativo y Narrativo:** soporte nativo para **caja de esquive (*bullet-hell*)** con patrones de proyectiles configurables y opciones de resolución pacífica (actuar, inspeccionar, negociar, perdonar y seguimiento de rutas morales). |
| **18** | 🚀 **Cronómetro Update** ⏳ | **Sistemas de Turno Seleccionables:** alternancia nativa por proyecto entre combate por turnos clásico, **ATB** (Active Time Battle con modo activo o espera) y **CTB / Ticks** (turnos dinámicos por velocidad y peso de habilidad) · barra/cola visual de orden de turnos con vista previa de retrasos o adelantos.<br>**Automatización y Balance:** modo auto-batalla con tácticas configurables por personaje (ofensivo, curación, ahorrar MP) · **simulador integrado de batallas** para correr cientos de combates automáticos, detectar desequilibrios y generar gráficas de curvas de dificultad.<br>**Roguelike y Generación Procedural:** generador modular de salas, pasillos y mazmorras con reglas de conexión, biomas y semillas reproducibles · sistemas de oleadas configurables · selección de mejoras/bendiciones al limpiar salas y **meta-progresión** persistente entre partidas (*runs*). |
| **19** | 🚀 **¿Plugins? y Automatización** ⏳ | **Todo lo que normalmente exige decenas de complementos externos, integrado de forma nativa:**<br>**• Automatización del Editor:** presets instantáneos de movimiento (2, 4, 6 y 8 direcciones + plataforma), generación de puertas, cofres, interruptores y teletransportes en un clic, plantillas de eventos comunes reutilizables y auto-conexión de controles (teclado, ratón, mando y táctil).<br>**• Exploración y Mapa:** sonidos de pisadas dinámicos según el terreno, huellas, polvo y salpicaduras · niebla de guerra (*Fog of War*) · minimapa dinámico y brújula · colisión por píxeles opcional · puzles listos para usar (empujar bloques, interruptores de peso, trepar, nadar) · globos de diálogo flotantes sobre NPCs, indicadores contextuales de interacción, reflejos en agua/espejos, viaje rápido (*Fast Travel*) y sistema de vehículos/monturas.<br>**• Combate Cinemático:** editor visual de secuencias de acción, cámara dinámica en batalla con zoom y paneo automático, transiciones de combate personalizables, sistema de **Ruptura y Escudos (*Break Shield*)**, barra de Límite/Overdrive, ataques combinados entre aliados, vista previa de daño antes de atacar, cambio de personajes en mitad del combate, robo y aprendizaje de habilidades enemigas (*Blue Magic*) y terrenos de batalla con efectos pasivos.<br>**• Equipo Especial y Extras:** reliquias/artefactos que alteran reglas del juego, ranuras de gemas/runas (*Sockets*), durabilidad y reparación, sistema de forja y mejora (`+1`, `+2`...), bonificaciones por sets de armadura, maestría por uso de armas y tablas de botín ponderadas · voces de texto por personaje, animación de letras (onda, temblor, arcoíris) y *Word Wrap* automático, elecciones con temporizador, minijuegos integrados (pesca, ganzúas, QTEs), reputación/facciones, notificaciones emergentes (*toasts*) y galería de arte / reproductor musical (*Jukebox*). |
| **20** | 🏆 **Crónicas Update (`v1.0-Master`)** ⏳ | **Sistemas Meta y Rejugabilidad:** sistema interno de **logros y trofeos** con notificaciones · modo ***New Game+*** con reglas configurables de qué se hereda y selector de capítulos.<br>**Scripting Opcional (GDScript Avanzado):** soporte **100 % opcional de GDScript** para llevar mecánicas, físicas o sistemas a medida a precisión extrema sin afectar el flujo visual · comando **`Ejecutar código (GDScript)`** integrable en cualquier evento o mecanismo con editor embebido y resaltado de sintaxis · sección opcional de **Scripts Globales** para definir funciones reutilizables desde todo el proyecto · API oficial estable **`CG`** (`CG.player`, `CG.map`, `CG.vars`, `CG.inventory`, `CG.currency`, `CG.open_shop`, `CG.craft`) desacoplada de las tripas internas del motor · aislamiento seguro de errores en `F5` con reportes claros por línea para que un script defectuoso nunca tumbe el editor.<br>**Plantillas de Inicio 1-Clic:** proyectos base jugables y listos para modificar por género (JRPG clásico, ARPG, Metroidvania, Granja/Simulador de vida y Terror/Aventura, tanto en `2D Clásico` como en `Diorama 2.5D`) demostrando todo el potencial del motor.<br>**Cierre y Congelación `v1.0-Master`:** perfilador integrado de rendimiento (FPS, memoria, tiempo de eventos y renderizado), auditoría y optimización final, empaquetado y exportación definitiva pulida, y **congelación estable de la versión 1.0 definitiva** antes de pasar a las expansiones de la Era Post-1.0. |

</details>

### 🌌 Era Post-1.0: Expansiones Avanzadas y Ecosistema (Fases 21–35)

<details>
<summary><b>📂 Ver Arco 3: Físicas extendidas, Shaders visuales, IA nodal y Óptica avanzada (Fases 21–25)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **21** | Físicas 2D/2.5D extendidas | Cuerpos rígidos avanzados · cuerdas, cadenas y resortes · terrenos/bloques destructibles · fluidos interactivos. |
| **22** | Partículas con física y Editor Visual de Shaders | Colisión real de partículas con el escenario · sub-emisores y estelas · grafo de nodos sin código para materiales reactivos (agua, disolución, contornos y shaders por entidad). |
| **23** | IA visual de enemigos y jefes | Árboles de comportamiento y máquinas de estados sin código · *pathfinding* 2D/2.5D con saltos, rampas y desniveles · patrones de fases para jefes. |
| **24** | Óptica avanzada, Lightmaps y Modo Foto | Horneado de *lightmaps* ligeros para Diorama 2.5D · reflejos planares en agua coherentes con día/noche · modo foto con cámara libre, captura y grabación integrada. |
| **25** | 🚀 **Péndulo Update** | *Streaming* continuo de mapas grandes sin pantallas de carga · clima extremo dinámico · proyecto *showcase* de mundo abierto en Diorama 2.5D. |

</details>

<details>
<summary><b>📂 Ver Arco 4: UX Pro, Narrativa nodal, Audio adaptativo y Mods (Fases 26–30)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **26** | UI reactiva y Modo Zen | Evolución de la Forja WYSIWYG con *data-binding* directo a cualquier variable del motor · paneles acoplables, perfiles de layout guardables y Modo Zen de mapeo. |
| **27** | Narrativa nodal y Localización | Editor visual de conversaciones ramificadas por nodos · accesorios de daltonismo y escalado de fuentes · gestor de idiomas (CSV/JSON) con cambio en vivo. |
| **28** | Audio profesional adaptativo | Música dinámica por capas (exploración/combate) · bucles con *crossfade* · sonido posicional 2D/2.5D · *reverb* y *ducking*. |
| **29** | 🚀 **Telón Update** | Editor de cinemáticas con línea de tiempo multipista (cámara, animaciones, diálogo, partículas, audio) y exportación directa a vídeo. |
| **30** | Ecosistema de Mods y Plugins del Editor | Soporte nativo de paquetes de mods (`.cge_mod`) para los juegos creados y extensiones personalizadas para el editor. |

</details>

<details>
<summary><b>📂 Ver Arco 5: Multijugador, Plataformas y Lanzamiento v2.0 (Fases 31–35)</b></summary>
<br>

| # | Fase | Qué trae |
| :---: | :--- | :--- |
| **31** | Multijugador local y en red | Cooperativo local y pantalla dividida · sincronización de entidades y eventos en red · lobbies y chat opcional. |
| **32** | Tiendas, plataformas y consolas | Integración con Steam (logros, Workshop, guardado en la nube) e itch.io · exportación nativa para macOS y paquete base de preparación para consolas. |
| **33** | Auditoría de rendimiento y calidad | Suite automatizada de regresión · *culling* y *batching* avanzado · manual técnico completo. |
| **34** | Beta pública y pulido final | Pruebas abiertas de estabilidad, corrección de bordes y optimización final multiplataforma. |
| **35** | 🏆 **Maestro Relojero 2.0 Update** | API final congelada · proyecto *showcase* multi-género 2D/2.5D · lanzamiento oficial de la era completa. |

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

- ✅ **Permitido sin pedir permiso:** Usar el editor para crear, distribuir, publicar o vender tus juegos (incluyendo el runtime exportado). **Sin regalías, sin pagos y sin suscripciones.** Tus juegos te pertenecen.
- ⛔ **No permitido sin permiso escrito de Kris'ZtS:** Copiar, redistribuir, vender, sublicenciar o publicar el editor ClockGears Engine, su código fuente o versiones modificadas, en todo o en parte de lo creado por ClockGears Studio.
- 🧩 **Código de Godot Engine:** Mantiene su licencia MIT y sus avisos de copyright originales (`© 2014-presente Godot Engine contributors`, `© 2007-2014 Juan Linietsky, Ariel Manzur`).

Consulta el texto completo en [`LICENSE-CLOCKGEARS.txt`](./LICENSE-CLOCKGEARS.txt) o desde el editor en **Ayuda → Acerca de → Licencia**.

---

<div align="center">

**Creado por Kris'ZtS · ClockGears Studio (2026)**

[![GitHub](https://img.shields.io/badge/GitHub-ClockGears--Engine-181717?logo=github)](https://github.com/krisztsa/ClockGears-Engine)
[![YouTube](https://img.shields.io/badge/YouTube-Kris'ZtS-dc2626?logo=youtube&logoColor=white)](https://www.youtube.com/@KrisZtS)

</div>
