# Primera tarea recomendada (mínima y segura)

## Meta
Tener un módulo base de transporte en Forge 1.16.5 con un pipe colocado en mundo, sin movimiento de ítems todavía.

## Entregables
- Proyecto Forge 1.16.5 creado.
- Mod carga en el menú de mods.
- Bloque `Pipe Core` registrado.
- `BlockEntity` asociado al pipe.

## Test manual
1. Ejecutar cliente en modo desarrollo.
2. Crear mundo creativo.
3. Darse el bloque `Pipe Core`.
4. Colocarlo en distintas orientaciones/posiciones.
5. Romper y recolocar varias veces.

## Criterio de aceptación
- Sin crasheos al colocar o romper.
- Sin logs de error repetitivos por tick.
- Estado del mundo se guarda/carga correctamente.

## Siguiente tarea al completar esto
Implementar movimiento lineal básico de un ítem entre dos pipes conectados.
