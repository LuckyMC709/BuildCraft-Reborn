# Plan realista para reconstruir BuildCraft en Forge 1.16.5 (por fases)

## Contexto
Este repositorio contiene una versión **muy antigua** de BuildCraft (estructura pre-Gradle/MCP clásico), por lo que un "port directo" a 1.16.5 no es una tarea segura ni rápida.

La forma correcta para evitar errores grandes es una **reimplementación incremental**:
- usar el código viejo como referencia de comportamiento,
- crear una base nueva en Forge 1.16.5,
- migrar una mecánica por vez,
- validar en juego antes de pasar a la siguiente.

---

## Objetivo general
Reconstruir BuildCraft por módulos, empezando por transporte (pipes), sin intentar portar todo de una sola vez.

## Estrategia de trabajo (orden recomendado)

### Fase 0 — Base técnica (obligatoria)
1. Crear proyecto nuevo Forge 1.16.5 (MDK) separado del código legacy.
2. Confirmar que compila y abre cliente con un bloque de prueba.
3. Definir paquete base y estructura de registro (bloques, ítems, block entities).

**Criterio de salida:** se ejecuta `runClient` sin errores y aparece un bloque de prueba en creativo.

### Fase 1 — Pipe mínimo (vertical slice)
1. Crear bloque `Pipe` simple (sin lógica compleja).
2. Agregar `BlockEntity` para estado interno básico.
3. Render/caja de colisión simple (cubo pequeño central).
4. Conexión visual mínima a vecinos compatibles.

**Criterio de salida:** se puede colocar, romper y reconectar pipe entre varios bloques.

### Fase 2 — Movimiento básico de ítems
1. Definir estructura interna para "paquetes" de ítems en tránsito.
2. Tick server-side para mover ítems entre nodos.
3. Entrada/salida simple con inventarios vanilla.
4. Sin prioridades ni filtros todavía.

**Criterio de salida:** ítems viajan de A a B de forma estable sin duplicación ni pérdida.

### Fase 3 — Conexiones y variantes
1. Mejorar reglas de conexión (direcciones válidas, estados de bloqueo).
2. Añadir una variante de pipe (ej. cobblestone/stone) con comportamiento diferente simple.
3. Definir base para futuras mejoras (filtros/routing).

### Fase 4 — Energía y máquinas iniciales
1. Motor básico (una sola tier).
2. Consumidor simple (por ejemplo un extractor básico).
3. Integración con red de pipes.

### Fase 5 — Sistemas avanzados
1. Tanques y fluidos.
2. Quarry simplificada.
3. Balance y UX.

---

## Reglas para evitar bloqueos
- No mezclar más de una mecánica grande por PR.
- Cada fase debe dejar el juego arrancable.
- Primero funcionalidad mínima, después optimización.
- Si algo rompe compatibilidad, revertir y dividir en tareas más chicas.

## Definición de "hecho" por tarea
Una tarea se considera lista sólo si cumple todo:
1. Compila.
2. `runClient` arranca.
3. Caso manual de prueba documentado.
4. No introduce errores en módulos previos.

---

## Backlog inicial sugerido (siguiente paso concreto)
1. Inicializar proyecto Forge 1.16.5 limpio (`buildcraft-reborn-1.16.5`).
2. Agregar mod id tentativo: `buildcraftreborn`.
3. Registrar un bloque de prueba: `debug_pipe_core`.
4. Documentar test manual: colocar/break en creativo.

---

## Qué NO hacer ahora
- No intentar copiar/pegar clases legacy de 1.12.2 o anteriores esperando que "compilen".
- No intentar implementar Quarry, fluidos y energía en el primer sprint.
- No mezclar migración de mappings/API con lógica de gameplay en un mismo cambio.

---

## Nota importante
Este plan asume una reconstrucción segura y progresiva. Un port completo "de una" desde este repositorio a Forge 1.16.5 tiene altísimo riesgo de error y retrabajo.
