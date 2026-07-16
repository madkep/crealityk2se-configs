# Cambios aplicados a v3

Fecha: 2026-07-16

Este documento registra los cambios realizados sobre la configuracion `v3` y las recomendaciones para el perfil eSun PETG de Orca Slicer.

## Archivos modificados

- `printer.cfg`
- `gcode_macro.cfg`
- `README_START_GCODE.md`

No se modificaron:

- `box.cfg`
- `box.cfg.1`
- `factory_printer.cfg`
- `moonraker.conf`
- `printer_params.cfg`
- `sensorless.cfg`

## Cambios en printer.cfg

### Resolucion de arcos

Antes:

```ini
[gcode_arcs]
resolution: 0.012
```

Ahora:

```ini
[gcode_arcs]
resolution: 0.5
```

Motivo: `0.012 mm` generaba aproximadamente 83 segmentos por milimetro en movimientos G2/G3. El nuevo valor reduce la carga del procesador y del planificador sin una perdida visible de precision en impresion 3D.

### Modo del driver Z

Antes:

```ini
[tmc2209 stepper_z]
stealthchop_threshold: 999999
```

Ahora:

```ini
[tmc2209 stepper_z]
stealthchop_threshold: 0
```

Motivo: el eje Z vuelve a SpreadCycle, igual que en la configuracion de fabrica. Proporciona mas torque y reduce el riesgo de perder pasos. El eje Z puede producir un poco mas de ruido.

### Proteccion de extrusiones largas

Antes:

```ini
max_extrude_only_distance: 1000.0
max_extrude_cross_section: 80
```

Ahora:

```ini
max_extrude_only_distance: 200.0
```

Motivo: las macros existentes realizan como maximo una extrusion aislada de 140 mm. El limite de 200 mm conserva margen suficiente para el CFS y protege contra errores de G-code. Al eliminar `max_extrude_cross_section: 80`, Klipper recupera su proteccion normal contra extrusiones anormalmente grandes durante movimientos XY.

### Ventilador del hotend

Antes:

```ini
heater_temp: 50
```

Ahora:

```ini
heater_temp: 40
```

Motivo: el ventilador comienza antes y reduce el riesgo de heat creep, especialmente con PETG o durante esperas prolongadas.

### Altura de desplazamiento durante bed mesh

Antes:

```ini
horizontal_move_z: 2
```

Ahora:

```ini
horizontal_move_z: 3
```

Motivo: agrega margen contra una cama inclinada, residuos o material adherido a la boquilla durante la medicion.

### Limites globales de movimiento

Antes:

```ini
max_velocity: 600
max_accel: 20000
max_accel_to_decel: 10000
square_corner_max_velocity: 200.0
```

Ahora:

```ini
max_velocity: 550
max_accel: 12000
max_accel_to_decel: 6000
square_corner_max_velocity: 15.0
```

Motivo: estos valores funcionan como limites de seguridad. El perfil de Orca solicita como maximo 500 mm/s, 10000 mm/s2 y 10 mm/s de jerk, por lo que conserva margen sin permitir ordenes accidentales extremadamente agresivas.

## Cambios en gcode_macro.cfg

### Qmode y Pressure Advance

Qmode dejo de establecer un Pressure Advance fijo de `0.05`. Tambien se elimino el guardado y restaurado de Pressure Advance al entrar y salir de Qmode.

Motivo: Pressure Advance pertenece al perfil de cada filamento. Qmode ya no reemplaza el valor calibrado por Orca ni restaura un valor antiguo despues de un cambio de material.

Qmode conserva sus cambios de velocidad:

```ini
ACCEL=2500
ACCEL_TO_DECEL=2500
VELOCITY=150
SQUARE_CORNER_VELOCITY=5
M220 S50
```

### Control de ventiladores M106 y M107

Los comandos ahora aceptan solamente:

- `P0`: ventilador de capa.
- `P2`: ventilador auxiliar.

Los comandos para `P1` u otro indice no soportado se ignoran y muestran un mensaje informativo.

Motivo: `[output_pin fan1]` esta desactivado. Antes, `M107 P1` podia intentar controlar un pin inexistente y detener la impresion con un error.

Ejemplos validos:

```gcode
M106 P0 S128
M106 P2 S255
M107 P0
M107 P2
```

### Macro invalida de limpieza

Se elimino `CLEAR_NOZZLE_STEP1`.

Motivo: contenia movimientos hasta `Y371.5`, fuera del limite fisico configurado de `Y227.5`. La macro no estaba siendo utilizada; `NEW_CLEAR_NOZZLE` continua usando `BOX_NOZZLE_CLEAN`.

### Limites de START_PRINT

Antes del inicio de la impresion se mantiene:

```gcode
M204 S5000
```

El valor temporal de accel-to-decel se cambio de 10000 a 2500:

```gcode
SET_VELOCITY_LIMIT ACCEL_TO_DECEL=2500
```

Motivo: evita un accel-to-decel superior a la aceleracion activa. Orca reemplaza posteriormente estos valores para cada tipo de movimiento.

### SPEED_TEST_LIMITS

Valores predeterminados actuales:

```ini
VELOCITY=550
ACCEL=5000
ACCEL_TO_DECEL=2500
SQUARE_CORNER=10
```

Motivo: la velocidad predeterminada coincide con el nuevo limite global y accel-to-decel queda al 50% de la aceleracion.

### Macros de prueba del CFS

Se reemplazaron tres usos de:

```gcode
SET_VELOCITY_LIMIT ACCEL=5000 ACCEL_TO_DECEL=30000
```

por:

```gcode
SET_VELOCITY_LIMIT ACCEL=5000 ACCEL_TO_DECEL=2500
```

Las macros afectadas son las rutinas de prueba de limpieza, corte y `PRINT_CLEAN`.

## G-code inicial de Orca

Usar este bloque en Machine start G-code:

```gcode
M220 S100
M221 S100

START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single] BED_SOAK=250

T[initial_no_support_extruder]
M109 S[nozzle_temperature_initial_layer]

G90
M83
M204 S1000
G92 E0

G1 Z3 F600
G1 Y150 F12000
G1 X0 F12000
G1 Z0.2 F600
G1 E0.8 F300
G1 X0 Y0 E9 F{filament_max_volumetric_speed[initial_extruder]/0.3*60}
G1 X150 Y0 E9 F{filament_max_volumetric_speed[initial_extruder]/0.3*60}
G92 E0
G1 Z1 F600
```

Cambios respecto al G-code anterior:

- Se agrego `M220 S100` para restablecer el multiplicador de velocidad.
- Se agrego `M221 S100` para restablecer el multiplicador global de flujo.
- Se agrego `G90` despues del cambio de herramienta.
- La aceleracion de la linea de purga se redujo de 5000 a 1000 mm/s2.
- Se agrego `G92 E0` antes de la purga.
- Se elimino el movimiento redundante `G1 X0 Y150 F6000`.

`BED_SOAK=250` espera 250 segundos despues de alcanzar la temperatura de cama. Se puede usar `180` para impresiones pequenas o cuando la cama ya estaba caliente.

Adaptive bed mesh debe permanecer desactivado en Orca porque `START_PRINT` mide una malla completa nueva.

## G-code final de Orca

Usar solamente:

```gcode
END_PRINT
```

No agregar despues `M104 S0`, `M140 S0`, `M107`, `G28` ni `M84`. La macro `END_PRINT` ya administra calentadores, ventiladores, estacionamiento, CFS y motores.

## Recomendaciones para Orca Slicer

### Impresora

- G-code flavor: Klipper.
- Adaptive bed mesh: desactivado.
- Travel speed: 500 mm/s.
- Travel acceleration: 10000 mm/s2.
- accel_to_decel: 50%.
- Jerk default: 8 mm/s.
- Jerk outer wall: 5 mm/s.
- Jerk inner wall: 8 mm/s.
- Jerk infill y travel: 10 mm/s.

### Perfil eSun PETG

- Nozzle: 245 C.
- Bed: 75 C.
- Flow ratio: 0.978, si fue calibrado con el rollo actual.
- Pressure Advance: 0.05, si fue calibrado.
- Max volumetric speed: 18 mm3/s, solamente si paso una prueba de flujo.
- Si el flujo no fue calibrado, comenzar con 15 mm3/s.

Confirmar en un archivo laminado que Orca genere uno de estos comandos:

```gcode
M900 K0.05
```

o:

```gcode
SET_PRESSURE_ADVANCE ADVANCE=0.05
```

### Velocidades recomendadas

| Movimiento | Actual mostrado | Recomendado |
| --- | ---: | ---: |
| First layer | 42 mm/s | 42 mm/s |
| Outer wall | 180 mm/s | 160 mm/s |
| Inner wall | 300 mm/s | 300 mm/s |
| Sparse infill | 270 mm/s | 270 mm/s |
| Internal solid infill | 250 mm/s | 250 mm/s |
| Top surface | 160 mm/s | 120-140 mm/s |
| Travel | 500 mm/s | 500 mm/s |

El limite de 18 mm3/s reduce aproximadamente la pared interna a 214 mm/s y el infill de 0.45 mm a 200 mm/s. Los valores nominales superiores no fuerzan al hotend mas alla del limite volumetrico.

### Aceleraciones recomendadas

| Movimiento | Actual mostrado | Recomendado |
| --- | ---: | ---: |
| Normal printing | 10000 mm/s2 | 8000 mm/s2 |
| Outer wall | 4500 mm/s2 | 4500 mm/s2 |
| Inner wall | 4500 mm/s2 | 4500 mm/s2 |
| Internal solid infill | 7000 mm/s2 | 7000 mm/s2 |
| First layer | 1000 mm/s2 | 1000 mm/s2 |
| Top surface | 2500 mm/s2 | 2500 mm/s2 |
| Travel | 10000 mm/s2 | 10000 mm/s2 |

Se puede mantener `Normal printing` en 10000 mm/s2 si no aparecen ringing, desplazamientos de capa o golpes mecanicos.

### Refrigeracion PETG

- Sin ventilacion durante las primeras 3 capas.
- Velocidad completa desde la capa 5.
- Part fan minimo: 30%.
- Part fan maximo: 35%.
- External bridges fan: 50-60% si los puentes caen.
- Auxiliary fan: apagado salvo pruebas especificas de puentes.
- Activar `Slow down for curled perimeters`.

La macro de ventilador aplica un PWM minimo. Por ese motivo, 30-35% solicitado en Orca equivale aproximadamente a 37-41% real en `fan0`.

### Multimaterial

- Mantener Prime Tower para trabajos con cambios de material o color.
- Desactivar Prime Tower para impresiones con un solo filamento.
- Mantener la velocidad maxima de la torre en 90 mm/s como punto de partida.

## Configuraciones conservadas

No se cambiaron estos valores porque requieren una calibracion o comprobacion fisica:

- Corrientes TMC de X, Y, Z y extrusor.
- Sensibilidad sensorless `SGTHRS`.
- PID del hotend y de la cama.
- Pressure Advance base de `printer.cfg`.
- Frecuencias y tipos de Input Shaper.
- `rotation_distance` del extrusor.
- Posiciones de corte, limpieza y extrusion del CFS.
- Pines de MCU, ventiladores, sensores y calentadores.
- Parametros internos de `prtouch_v3`.
- Limites de temperatura del hotend y de la cama.

## Validacion recomendada

Aplicar la configuracion y realizar estas pruebas en orden:

1. Ejecutar `FIRMWARE_RESTART` y comprobar que Klipper no reporte errores de configuracion.
2. Verificar que el ventilador del hotend encienda al superar 40 C.
3. Ejecutar `G28` y observar el homing sensorless de X e Y.
4. Confirmar el movimiento correcto y ligeramente mas audible del eje Z.
5. Ejecutar `CALIBRATE_PRINT_MESH BED_TEMP=75 BED_SOAK=180`.
6. Revisar que la boquilla no roce la cama durante los desplazamientos de la malla.
7. Laminar e imprimir un cubo pequeno con el perfil PETG.
8. Revisar primera capa, ringing, esquinas, superficie superior y puentes.
9. Probar un cambio de filamento del CFS antes de iniciar una impresion multimaterial larga.

No habia una instalacion local de Klipper disponible para ejecutar su validador. La comprobacion final de sintaxis debe realizarse al ejecutar `FIRMWARE_RESTART` en la impresora.
