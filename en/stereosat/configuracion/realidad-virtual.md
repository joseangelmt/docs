# Virtual reality
<!-- id: stereosat.config.realidad-virtual -->
<!-- origen: 140d1011073bf7a16b36b401468a48b60f0c732e -->

The "Virtual reality" section adjusts the window displayed by the ["VR window"](../pestana-inicio/vision-estereoscopica.md)
command (VR stands for virtual reality) in your VR headset. The
window is flat and stays fixed in the room.

| Option | Range | Default | Effect |
|---|---|---|---|
| "Window width (m)" | From 0,3 to 3 meters, inclusive | 1 | The width of the window; its height is 9/16 of its width |
| "Distance (m)" | From 0,5 to 5 meters, inclusive | 1,2 | The distance from your head to the center of the window when you recenter it |
| "Passthrough" | On or off | On | Shows the room around the window |

"Passthrough" (seeing your real surroundings through the headset) works if the headset and its OpenXR
runtime (the Khronos standard for virtual reality) support it. If the last headset used does not support it,
the option's description indicates this.

Changes also apply to a session in progress. To reposition the window in front of your head, use
"Recenter VR window".
