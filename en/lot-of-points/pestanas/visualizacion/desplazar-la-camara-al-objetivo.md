# Move the camera to the target
<!-- id: lop.navigate.goto -->
<!-- origen: d36c806bc6b152fba525858e97fb43d77610fe4c -->

**Move the camera to the target (localized point or sphere)** enters the pointed spherical photo or moves the camera close to the pointed point. The command has no button.

Run the command in one of these ways:

* Use the mouse action assigned to this command in [Settings](../../configuracion.md): by default, double-clicking with the left button.
* Start the command from the command box (`Enter` key) or with a keyboard shortcut, and click the destination.

If the pointer ray crosses a sphere, Lot Of Points enters the photo of the sphere. Otherwise, it moves the camera close to the located point, up to the distance set in **Distance to the selected point at which the camera is to be positioned** (10 cloud units by default). If there is no sphere and no point, the camera does not move. The command ends with the click. If you press the `Esc` key before clicking, the command ends without moving the camera.
