# Technical Preferences

<!-- Populated by /setup-engine. Updated as the user makes decisions throughout development. -->
<!-- All agents reference this file for project-specific standards and conventions. -->

## Engine & Language

- **Engine**: Godot 4.6
- **Language**: GDScript
- **Rendering**: Godot 2D Renderer (CanvasItem, GPU particles)
- **Physics**: Jolt Physics (default desde Godot 4.6)

## Input & Platform

<!-- Written by /setup-engine. Read by /ux-design, /ux-review, /test-setup, /team-ui, and /dev-story -->
<!-- to scope interaction specs, test helpers, and implementation to the correct input methods. -->

- **Target Platforms**: Mobile (iOS / Android)
- **Input Methods**: Touch
- **Primary Input**: Touch (joystick virtual izquierdo + botones flotantes lado derecho)
- **Gamepad Support**: None
- **Touch Support**: Full
- **Platform Notes**: Todo el UI debe ser operable con pulgares. Sin interacciones hover-only. Zona segura mínima de 44px para botones táctiles. Diseñar para ratio 9:16 vertical (1080x1920 / 720x1280).

## Naming Conventions

- **Classes**: PascalCase (e.g., `PlayerShip`, `EnemyMech`)
- **Variables**: snake_case (e.g., `move_speed`, `current_health`)
- **Signals/Events**: snake_case pasado (e.g., `health_changed`, `ship_switched`, `parry_triggered`)
- **Files**: snake_case matching clase (e.g., `player_ship.gd`, `enemy_mech.gd`)
- **Scenes/Prefabs**: PascalCase matching nodo raíz (e.g., `PlayerShip.tscn`, `BiomeDesert.tscn`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_HEALTH`, `PARRY_WINDOW_FRAMES`, `BASE_DAMAGE`)

## Performance Budgets

- **Target Framerate**: 60 fps
- **Frame Budget**: 16.6 ms
- **Draw Calls**: ≤ 100 por frame (target móvil mid-range Android)
- **Memory Ceiling**: 512 MB RAM activa (dispositivos con 3GB total, ej. mid-range 2022+)

## Testing

- **Framework**: GUT (Godot Unit Testing) v7.x
- **Minimum Coverage**: Sistemas de gameplay críticos (parry timing, stats, gacha weights)
- **Required Tests**: Fórmulas de balance, sistema de parry, cálculo de stats, distribución de pesos gacha

## Forbidden Patterns

<!-- Add patterns that should never appear in this project's codebase -->
- [None configured yet — add as architectural decisions are made]

## Allowed Libraries / Addons

<!-- Add approved third-party dependencies here -->
- [None configured yet — add as dependencies are approved]

## Architecture Decisions Log

<!-- Quick reference linking to full ADRs in docs/architecture/ -->
- [No ADRs yet — use /architecture-decision to create one]

## Engine Specialists

<!-- Written by /setup-engine when engine is configured. -->
<!-- Read by /code-review, /architecture-decision, /architecture-review, and team skills -->
<!-- to know which specialist to spawn for engine-specific validation. -->

- **Primary**: godot-specialist
- **Language/Code Specialist**: godot-gdscript-specialist (all .gd files)
- **Shader Specialist**: godot-shader-specialist (.gdshader files, VisualShader resources)
- **UI Specialist**: godot-specialist (no dedicated UI specialist — primary covers all UI)
- **Additional Specialists**: godot-gdextension-specialist (GDExtension / native C++ bindings only)
- **Routing Notes**: Invoke primary for architecture decisions, ADR validation, and cross-cutting code review. Invoke GDScript specialist for code quality, signal architecture, static typing enforcement, and GDScript idioms. Invoke shader specialist for material design and shader code. Invoke GDExtension specialist only when native extensions are involved.

### File Extension Routing

<!-- Skills use this table to select the right specialist per file type. -->
<!-- If a row says [TO BE CONFIGURED], fall back to Primary for that file type. -->

| File Extension / Type | Specialist to Spawn |
|-----------------------|---------------------|
| Game code (.gd files) | godot-gdscript-specialist |
| Shader / material files (.gdshader, VisualShader) | godot-shader-specialist |
| UI / screen files (Control nodes, CanvasLayer) | godot-specialist |
| Scene / prefab / level files (.tscn, .tres) | godot-specialist |
| Native extension / plugin files (.gdextension, C++) | godot-gdextension-specialist |
| General architecture review | godot-specialist |
