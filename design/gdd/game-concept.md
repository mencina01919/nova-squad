# Game Concept: NOVA SQUAD

*Created: 2026-04-20*
*Status: Draft*

---

## Elevator Pitch

> Es un roguelike de naves espaciales para móvil donde lideras un escuadrón de
> 3 mecas con clases ataque/defensa/apoyo. Cambias de nave en tiempo real
> activando parry, combos de equipo y gestión de cooldowns simultáneos. Cada
> run construyes una composición nueva desde el gacha y avanzas por 4 biomas
> hostiles — desierto, hielo, volcánico, espacio — hasta conquistar el cosmos.

---

## Core Identity

| Aspecto | Detalle |
|---|---|
| **Género** | Roguelike / Shmup vertical / Gacha |
| **Plataforma** | Móvil (iOS / Android) |
| **Audiencia objetivo** | Jugadores mid-core/hardcore, 18-35 años |
| **Jugadores** | Single-player |
| **Duración de sesión** | 20-40 minutos por run completo |
| **Monetización** | F2P + Gacha (naves y equipamiento) |
| **Scope estimado** | Grande (18-24 meses, dev solo) |
| **Títulos comparables** | Hades, Archero, Genshin Impact |

---

## Core Fantasy

Eres un comandante de escuadrón que convierte cada ataque enemigo en una
oportunidad táctica. La victoria no viene de los reflejos más rápidos sino de
leer el campo de batalla, construir la composición correcta y ejecutar el
cambio de nave en el momento exacto. Cada run es un rompecabezas nuevo donde
las piezas son las naves que el gacha te dio hoy.

---

## Unique Hook

Como Genshin Impact, PERO es un shmup vertical — las habilidades de tus 3
naves crean combos de equipo visuales y satisfactorios en tiempo real, y
cambiar de nave en el momento justo convierte los proyectiles enemigos en tu
poder.

---

## Visual Identity Anchor

**Dirección visual**: Pixel art de combate + atmósfera dibujada a mano estilo Hades

**Regla visual central**: Los sprites de naves y proyectiles son pixel art
nítido y legible; los fondos de biomas y pantallas de UI son arte dibujado a
mano con pinceladas cálidas y personalidad artística propia.

**Principios visuales:**

1. **Contraste de lectura** — Los elementos de gameplay (naves, proyectiles,
   enemigos) siempre tienen siluetas claras contra fondos elaborados.
   *Test*: ¿Puedo leer la pantalla de un vistazo sin buscar mi nave?

2. **Biomas con carácter** — Cada bioma tiene paleta, iluminación y
   temperatura de color propias. El arte de fondo comunica el peligro del
   lugar sin texto.
   *Test*: ¿Al ver el fondo puedo adivinar el bioma sin ninguna UI?

3. **Mecas con identidad cultural** — Los diseños de enemigos mecas integran
   elementos del bioma en su estructura mecánica (arena en las articulaciones,
   hielo como coraza, magma como fuente de energía).
   *Test*: ¿Este meca podría existir en otro bioma? Si sí, rediseñar.

**Filosofía de color**:
- Desierto: Ocres, naranjas, sombras largas — calidez opresiva
- Hielo: Azules fríos, blancos, destellos cristalinos — silencio peligroso
- Volcánico: Rojos, negros, magma naranja — caos contenido
- Espacio (final): Negro profundo, nebulosas pintadas a mano, escala cósmica

---

## Player Experience Analysis (MDA Framework)

### Target Aesthetics

| Aesthetic | Prioridad | Cómo la entregamos |
|---|---|---|
| **Challenge** (maestría, obstáculos) | 1 | Dificultad alta, parry con timing, bosses con fases |
| **Fantasy** (identidad, poder) | 2 | Comandante de escuadrón con naves únicas por clase |
| **Discovery** (exploración, sistemas) | 3 | Lore en los mecas, sinergias ocultas entre naves |
| **Expression** (creatividad, builds) | 4 | Composiciones de equipo únicas cada run |
| **Sensation** (placer sensorial) | 5 | Arte Hades, feedback visual del parry, explosiones pixel |
| **Narrative** | N/A | El lore está en el mundo, no en cutscenes |
| **Fellowship** | N/A | Single-player puro |
| **Submission** | N/A | Este juego exige atención, no relaja |

### Key Dynamics

- Los jugadores experimentarán composiciones para encontrar combos de sinergia
- Los jugadores aprenderán los patrones de cada boss entre muertes hasta dominarlos
- Los jugadores buscarán activamente proyectiles "pareables" en lugar de evitar todo
- Los jugadores coleccionarán naves para expandir sus opciones de build

### Core Mechanics

1. **Cambio de nave con parry** — Al cambiar en la ventana correcta, el
   proyectil enemigo se refleja como habilidad de entrada de la nave nueva
2. **Sistema de clases** — Ataque (DPS), Defensa (absorción/escudo), Apoyo
   (buff/debuff); la composición 1-1-1 no es obligatoria pero sí óptima
3. **Cooldowns independientes por nave** — Cada nave tiene su habilidad activa
   con cooldown propio; cambiar optimiza el daño continuo del escuadrón
4. **Roguelike con biomas** — 4 biomas procedurales con salas y boss final;
   cada run tiene ítems de equipamiento distintos
5. **Gacha de naves y equipamiento** — Meta-progresión que expande el roster;
   el gacha da opciones estratégicas, no poder obligatorio

---

## Player Motivation Profile

### Necesidades Psicológicas (SDT)

| Necesidad | Cómo se satisface | Intensidad |
|---|---|---|
| **Autonomía** | Composición libre de equipo cada run; builds únicas por equipamiento | Core |
| **Competencia** | El parry da feedback inmediato de maestría; biomas escalan la dificultad | Core |
| **Relación** | Las naves tienen personalidad visual (estilo Hades); el jugador se apega a su roster | Supporting |

### Perfil de Jugador (Bartle)

- [x] **Achievers** — Coleccionar todas las naves, completar todos los biomas, logros
- [x] **Competitors** — Alta dificultad, runs perfectas, dominar el parry
- [x] **Explorers** — Descubrir sinergias ocultas, lore de los mecas, arte de biomas
- [ ] Socializers — No aplica (single-player)

### Flow State Design

- **Onboarding**: Tutorial de 3 salas — 1 bioma desierto para aprender
  movimiento + disparo automático, 1 sala con proyectiles pareables para
  enseñar el parry, 1 boss simplificado como validación
- **Escalado de dificultad**: Bioma 1 (desierto) enseña mecánicas, bioma 2
  (hielo) introduce velocidad, bioma 3 (volcánico) fuerza el cambio de nave,
  bioma 4 (espacio) es el test completo
- **Claridad de feedback**: El parry tiene flash visual + sonido distinto;
  el combo de equipo tiene indicador visual; cada muerte muestra "murió por X"
- **Recuperación del fracaso**: Muerte instantánea a nueva run — sin pantallas
  largas; el gacha da algo entre runs para compensar la frustración

---

## Core Loop

### Momento a Momento (30 segundos)

El jugador mueve la nave activa con joystick virtual izquierdo. Los disparos
son automáticos. La atención se enfoca en: leer los proyectiles entrantes
(¿parable o no?), decidir cuándo cambiar de nave (parry + cooldown óptimo +
sinergia de equipo), y posicionarse para el siguiente patrón. La pregunta
constante es: *¿cambio ahora o espero?*

### Corto Plazo (5 minutos)

Un encuentro completo: oleadas de enemigos mecas + posible mini-boss. El
jugador construye el ritmo de su escuadrón, descubre qué clase funciona mejor
contra el tipo de enemigo actual, y recoge el ítem de equipamiento de la sala.
Aquí nace el "una sala más" — siempre hay algo por descubrir en la siguiente.

### Nivel de Sesión (20-40 minutos)

Un run completo: 4 biomas × 3-4 salas + boss = ~16-20 encuentros. La tensión
máxima llega en bioma 3 cuando el jugador tiene el equipo construido y siente
que "puede llegar esta vez". Un error en bioma 4 es el cliffhanger que genera
el siguiente run.

### Progresión a Largo Plazo

El gacha desbloquea nuevas naves (roster de 15+ en visión completa). El
equipamiento coleccionado crea combinaciones de stats únicas. El jugador
mejora en dominar patrones de biomas — la curva de habilidad es real, no solo
progresión de números.

### Ganchos de Retención

- **Curiosidad**: ¿Qué nave sale en el próximo pull? ¿Qué boss hay en bioma 4?
- **Inversión**: Roster coleccionado, equipamiento acumulado, dominio de patterns
- **Maestría**: El parry perfecto es una habilidad learnable; siempre hay más por dominar
- **Social**: N/A (single-player; futuro: leaderboards por run score)

---

## Game Pillars

### Pilar 1: Muerte con Dignidad
Perder se siente justo, nunca arbitrario — siempre hay un "debí haber hecho X"
claro después de morir.

*Test de diseño*: Si el jugador dice "qué injusto", fallamos este pilar.
Un ataque que mata sin previo aviso no entra al juego.

### Pilar 2: Lectura antes de Reacción
Cada patrón enemigo es legible antes de ser esquivable — la información
siempre está disponible para el jugador que presta atención.

*Test de diseño*: Si un ataque no telegrafía su intención (color, movimiento,
sonido anticipatorio), no se implementa.

### Pilar 3: Builds que Narran
La composición de equipo cuenta una historia táctica — ataque/defensa/apoyo
tienen roles claros y distintos que generan estrategias únicas.

*Test de diseño*: Si tres naves del mismo tipo son siempre la mejor opción,
el sistema de clases falló.

### Pilar 4: Colección con Propósito
El gacha da poder real estratégico, no solo cosmético — cada nave nueva abre
nuevas estrategias que antes no existían.

*Test de diseño*: Si una nave nueva no cambia cómo juegas, no pasa el corte.

### Pilar 5: Mundo que Respira
Los biomas son personajes, no fondos — los enemigos mecas reflejan su
ambiente en diseño, comportamiento y mecánicas.

*Test de diseño*: Si un meca podría existir en cualquier bioma sin cambiar
nada, necesita rediseño.

### Anti-Pilares

- **NO es pay-to-win**: El gacha da opciones estratégicas, no poder numérico
  obligatorio. Comprometer esto destruye la confianza del jugador.
- **NO es bullet hell puro**: La velocidad no reemplaza la lectura táctica.
  El parry existe para que haya momentos de intención, no solo reflejos.
- **NO tiene grinding obligatorio**: Cada run es válido sin farmeo previo.
  Forzar repetición sin variedad destruye el loop roguelike.
- **NO tiene historia principal narrada**: El lore está en las naves, los
  mecas y el mundo. Cutscenes largas rompen el ritmo roguelike.

---

## Inspiración y Referencias

| Referencia | Qué tomamos | Nuestro giro | Por qué importa |
|---|---|---|---|
| **Hades** | Arte atmosférico, roguelike rejugable, lore en el mundo | Mecánica de parry en cambio de nave, no en arma | Prueba que roguelikes con arte elaborado venden en masa |
| **Genshin Impact** | Cambio de personaje mid-combat, clases con roles, gacha profundo | Vertical shmup en lugar de RPG de mundo abierto | Prueba que el cambio de personaje como mecánica central es adictivo |
| **Sekiro** | Parry con timing preciso, dificultad que se siente justa, satisfacción de dominar | El parry aquí activa habilidades activas, no contraataques | Prueba que la dificultad alta con reglas claras genera satisfacción extrema |
| **Archero** | Shmup roguelike móvil con auto-disparo, corto por sesión | Arte elaborado, sistema de clases, mayor profundidad táctica | Prueba que el formato shmup roguelike funciona masivamente en móvil |

**Inspiraciones no-juego**: Arte conceptual de Blame! (Tsutomu Nihei) para
los mecas, estética de Moebius para los fondos espaciales, paletas de color
de Into the Breach para la legibilidad en pantalla pequeña.

---

## Target Player Profile

| Atributo | Detalle |
|---|---|
| **Rango de edad** | 18-35 años |
| **Experiencia gaming** | Mid-core a hardcore |
| **Disponibilidad de tiempo** | Sesiones de 20-40 min, varias veces por semana |
| **Plataforma preferida** | Móvil (principal), desktop (secundario futuro) |
| **Juegos actuales** | Genshin Impact, Archero, Hades, Dead Cells |
| **Qué buscan** | Profundidad táctica en sesiones cortas; colección con propósito |
| **Qué los alejaría** | Pay-to-win, grind sin variedad, controls imprecisos en touch |

---

## Technical Considerations

| Consideración | Evaluación |
|---|---|
| **Engine** | Godot 4.6 — 2D nativo, exporta a Android/iOS, sin royalties |
| **Desafíos técnicos clave** | Parry con timing en touch, rendimiento con muchos proyectiles, sistema gacha |
| **Estilo de arte** | Pixel art (sprites/gameplay) + dibujado a mano (fondos/UI) |
| **Complejidad del pipeline de arte** | Alta — dos pipelines distintos; el arte Hades requiere artista dedicado |
| **Audio** | Moderate — música por bioma + SFX de combate con feedback de parry |
| **Networking** | Ninguno (MVP); futuro: leaderboards |
| **Volumen de contenido** | 4 biomas × 4 salas + 4 bosses; 15+ naves; 30+ items de equipo |
| **Sistemas procedurales** | Orden de salas procedural; stats de ítems con rangos; sin generación de mapas |

---

## Risks and Open Questions

### Riesgos de Diseño
- El parry en touch puede tener ventana de timing demasiado estrecha → requiere
  playtest temprano con usuarios reales en mobile
- El sistema de 3 naves puede abrumar a nuevos jugadores → el tutorial debe
  introducir una nave a la vez
- El gacha puede desequilibrar la progresión si no se balancean bien las stats

### Riesgos Técnicos
- Rendimiento con bullet hell (100+ proyectiles) en dispositivos móviles mid-range
- El parry requiere detección de colisión precisa con timing de frames en touch
- Dos pipelines de arte (pixel + mano alzada) requieren herramientas distintas

### Riesgos de Mercado
- Mercado móvil saturado con shmups; diferenciación por arte y profundidad táctica
- Arte estilo Hades eleva las expectativas visuales — subestimarlo destruye la percepción

### Riesgos de Scope
- El arte dibujado a mano es el cuello de botella más grande del proyecto
- 4 biomas × diseño único de mecas = ~12 tipos de enemigos únicos — contenido alto
- El sistema gacha necesita economía balanceada desde el día 1

### Open Questions
- ¿La ventana de parry óptima en touch es de 3, 5 o 8 frames? → Resolver con
  prototipo en semana 2-3
- ¿El gacha debe dar naves completas o fragmentos? → Depende del modelo de
  monetización; decidir antes de implementar
- ¿Los biomas tienen orden fijo o aleatorio? → Orden fijo para curva de dificultad
  controlada (respuesta provisional)

---

## MVP Definition

**Hipótesis central**: Los jugadores encuentran el loop de cambio de nave con
parry + composición de clases engaging durante sesiones de 20+ minutos.

**Requerido para MVP**:
1. 1 bioma (desierto), 3-4 salas + 1 boss
2. 3 naves (una de cada clase: ataque, defensa, apoyo)
3. Sistema de cambio de nave con parry funcional
4. 5 ítems de equipamiento básicos
5. Disparo automático + habilidad activa por nave
6. Controles touch: joystick virtual + botón de cambio de nave

**Explícitamente fuera del MVP**:
- Sistema gacha (reemplazar con selección directa de nave)
- Los biomas 2, 3 y 4
- Arte estilo Hades (placeholder pixel art para MVP)
- Sistema de stats complejo (versión simplificada)
- Progresión persistente entre runs

### Scope Tiers

| Tier | Contenido | Features | Timeline |
|---|---|---|---|
| **MVP** | 1 bioma, 3 naves, 5 ítems, 1 boss | Core loop: parry + clases + touch | 4-8 semanas |
| **Vertical Slice** | 2 biomas, 6 naves, 15 ítems, 2 bosses | Gacha básico, stats, progresión | 6-9 meses |
| **Alpha** | 4 biomas, 12 naves, 30 ítems, 4 bosses | Todos los sistemas, arte placeholder | 12-15 meses |
| **Full Vision** | 4 biomas completos, 15+ naves, arte Hades | Todo polished, gacha completo | 18-24 meses |

---

## Next Steps

- [ ] `/setup-engine godot 4.6` — Configurar engine y poblar referencia de versión
- [ ] `/art-bible` — Establecer identidad visual antes de escribir GDDs
- [ ] `/design-review design/gdd/game-concept.md` — Validar completitud del concepto
- [ ] `/map-systems` — Descomponer en sistemas con dependencias y prioridades
- [ ] `/design-system` × N — GDD por sistema en orden de dependencia
- [ ] `/create-architecture` — Blueprint técnico maestro
- [ ] `/gate-check pre-production` — Validar antes de comprometerse a producción
- [ ] `/prototype parry-system` — Validar el loop core antes de implementar todo
