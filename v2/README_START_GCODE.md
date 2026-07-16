# Orca start g-code para v2

Usar este start g-code en Orca:

```gcode
START_PRINT EXTRUDER_TEMP=[nozzle_temperature_initial_layer] BED_TEMP=[bed_temperature_initial_layer_single] BED_SOAK=60
T[initial_no_support_extruder]
M109 S[nozzle_temperature_initial_layer]
M204 S5000
G1 Z3 F600
M83
G1 Y150 F12000
G1 X0 F12000
G1 Z0.2 F600
G1 X0 Y150 F6000
G1 E0.8 F300
G1 X0 Y0 E9 F{filament_max_volumetric_speed[initial_extruder]/0.3*60}
G1 X150 Y0 E9 F{filament_max_volumetric_speed[initial_extruder]/0.3*60}
G92 E0
G1 Z1 F600
SKEW_PROFILE LOAD=CaliFlower
```

Desactivar adaptive bed mesh en Orca para este perfil.

`BED_SOAK=60` espera 60 segundos despues de que la cama llega a temperatura, limpia la boquilla y despues mide el mesh.

La macro mide siempre toda la cama usando la configuracion `[bed_mesh]` de `printer.cfg`.
