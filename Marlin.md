
## Essential Marlin config options for probe

### `Configuration.h`

```
#define Z_MIN_PROBE_USES_Z_MIN_ENDSTOP_PIN
#define FIX_MOUNTED_PROBE
#define PROBING_HEATERS_OFF       // Turn heaters off when probing
#define PROBING_FANS_OFF          // Turn fans off when probing
#define DELAY_BEFORE_PROBING 125  // (ms) To prevent vibrations from triggering piezo sensors
#define X_PROBE_OFFSET_FROM_EXTRUDER 0  // X offset: -left  +right  [of the nozzle]
#define Y_PROBE_OFFSET_FROM_EXTRUDER 0  // Y offset: -front +behind [the nozzle]
#define Z_PROBE_OFFSET_FROM_EXTRUDER 0  // Z offset: -below +above  [the nozzle]
#define Z_PROBE_SPEED_FAST HOMING_FEEDRATE_Z
#define Z_PROBE_SPEED_SLOW (Z_PROBE_SPEED_FAST / 3)
#define Z_CLEARANCE_DEPLOY_PROBE   1 // Z Clearance for Deploy/Stow
#define Z_CLEARANCE_BETWEEN_PROBES  1 // Z Clearance between probe points
#define Z_HOMING_HEIGHT 1  // (in mm) Minimal z height before homing (G28) for Z clearance above the bed, clamps, ...
#define AUTO_BED_LEVELING_UBL
#elif ENABLED(AUTO_BED_LEVELING_UBL)
  #define UBL_MESH_INSET 0          // Mesh inset margin on print area
  #define GRID_MAX_POINTS_X 5      // Don't use more than 15 points per axis, implementation limited.
  #define GRID_MAX_POINTS_Y GRID_MAX_POINTS_X
```

### `Configuration_adv.h`

```
#if ENABLED(CUSTOM_USER_MENUS)

  #define USER_DESC_1 "Auto Home"
  #define USER_GCODE_1 "G28 X0 Y0" "\n" "G90" "\n" "G0 X100 Y100 F3000" "\n" "G28 Z0"

  #define USER_DESC_2 "Auto Level"
  #define USER_GCODE_2 "G28 Z0" "\n" "G29 P1" "\n" "G29 T"
```

### Notes

`Z_SAFE_HOMING` is not used, as it interferes with advanced calibration scenarios
