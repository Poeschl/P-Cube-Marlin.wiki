Those codes are used by Cura.

Start G-Code:

```gcode
; Octolapse Settings
; --- Global Settings
; layer_height = {layer_height}
; smooth_spiralized_contours = {smooth_spiralized_contours}
; magic_mesh_surface_mode = {magic_mesh_surface_mode}
; machine_extruder_count = {machine_extruder_count}
; --- Single Extruder Settings
; speed_z_hop = {speed_z_hop}
; retraction_amount = {retraction_amount}
; retraction_hop = {retraction_hop}
; retraction_hop_enabled = {retraction_hop_enabled}
; retraction_enable = {retraction_enable}
; retraction_speed = {retraction_speed}
; retraction_retract_speed = {retraction_retract_speed}
; retraction_prime_speed = {retraction_prime_speed}
; speed_travel = {speed_travel}

G28 ;Home Axes
M140 S{material_bed_temperature}
G90 ;Ensure absolute
G21 ;Ensure mm
M420 S1 Z10.0 ; Enable Autolevel and fade height
M190 S{material_bed_temperature}
G4 S60 ;Wait for heated bed
@Octolapse take-snapshot
@Octolapse stop-snapshots
G34 T0.25 ;Z-Align to target
G29 L1 ;Load Mesh 1
G29 J2 ;Position Mesh
;G29 T ;Bed-Level
M104 S{material_print_temperature} 
G92 E0 ;Reset extruder
G0 X5 Y10 Z1 F9000
M109 S{material_print_temperature}
M400
;Make wipe Zigzag
G1 E8 F500
G4 P200
G1 X10 Z0.2 F1200
G1 X13 E8.3
G1 Y5 E8.6
G1 X15 E8.9
G1 Y10 E9.2
G1 X17 E9.5
G1 Y5 E9.8
G1 X19 E10.1
G1 Y10 E10.4
G1 X21 E10.7
G1 Y5 E11
G1 X23 E11.3
G1 Y10 E11.6
G1 X25 E11.9
G1 Y5 E12.2
G1 X27 E12.5
G1 Y10 E12.8
G1 X35 Z1 F6000
G4 P500
G1 X40 Z0.15 F1200
G1 Y5 E13
G1 X42 
G1 Y10 E13.3
G1 X44
G1 Y5
G1 X46 
G1 Y10
G1 X100
G1 X150 Z5 F9000 
G92 E0
@Octolapse start-snapshots
```

End G-Code:

```gcode
M104 S0
M140 S0
M107
G92 E0
G0 E-4 F500
G0 X280 Y280 F15000
G0 Z200 F15000
M18 XYE
```