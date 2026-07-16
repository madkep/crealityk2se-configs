# Orca g-code y perfil recomendado para v3

Usar este start g-code en Orca:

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

Usar solamente este end g-code:

```gcode
END_PRINT
```

Desactivar adaptive bed mesh en Orca para este perfil.

`BED_SOAK=250` espera 250 segundos despues de que la cama llega a temperatura, limpia la boquilla y despues mide el mesh.
Para impresiones pequenas se puede reducir a 180 segundos.

La macro mide siempre toda la cama usando la configuracion `[bed_mesh]` de `printer.cfg`.

## Perfil eSun PETG 0.4 mm

Valores recomendados como punto de partida para el perfil mostrado:

- G-code flavor: Klipper.
- Nozzle: 245 C.
- Bed: 75 C.
- Flow ratio: 0.978, si fue calibrado con este rollo.
- Pressure Advance: 0.05, si fue calibrado. Confirmar que el archivo laminado contiene `M900 K0.05` o `SET_PRESSURE_ADVANCE ADVANCE=0.05`.
- Max volumetric speed: 18 mm3/s, solo si el test de flujo no muestra extrusion mate, huecos o saltos del extrusor.
- First layer: 42 mm/s y 1000 mm/s2.
- Outer wall: 160 mm/s para mejor acabado; 180 mm/s sigue dentro del limite de flujo.
- Inner wall: 300 mm/s. Orca la limita a unos 214 mm/s por flujo.
- Sparse infill: 270 mm/s. Orca lo limita a unos 200 mm/s por flujo.
- Top surface: 120-140 mm/s para mejorar el acabado.
- Travel: 500 mm/s y 10000 mm/s2.
- Normal acceleration: 8000-10000 mm/s2.
- Wall acceleration: 4500 mm/s2.
- Top acceleration: 2500 mm/s2.
- accel_to_decel: 50%.
- Part fan: 30-35%. La macro aplica un minimo electrico, por lo que equivale aproximadamente a 37-41% real.
- External bridges fan: 50-60% si los puentes caen; mantener 35% si ya salen bien.
- Auxiliary fan: apagado para PETG salvo pruebas especificas de puentes.
- Prime tower: activada solo para trabajos multimaterial.

Si calibras skew y agregas un perfil valido en Klipper, puedes cargarlo al final con:

```gcode
SKEW_PROFILE LOAD=<nombre_del_perfil>
```
