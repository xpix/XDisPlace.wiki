That's a worklflow for me a nite to discover which steps can i include as automatic processes.

* dia = outside diameter of endmill

|Describe|G-Code|Automatic|Process|
|---|---|---|---|
|Move Z to secure position|manual||Cut|
|Homing|G28.2 X0 Y0|X|Cut|
|Set Zero from Platform|G10 L2 P1 X-133.5 Y108.5|X|Cut|
|Move to Toolchange|G0 Z5 Y-100 X0|X|Cut|
|Toolchange **Cutter**|manual||Cut|
|Touchprobe|G0 X-_(2*dia)_ _Y-(2*dia)_\nG38.2 Z-10 F22|X|Cut|



