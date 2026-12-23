# Virtual reality
<!-- id: realidad-virtual -->
<!-- origen: 6d66e6a6d26dad0a7fa7fc75b249c4ecfe2914d4 -->

The **Virtual reality** stereo type shows the photogrammetric window in a virtual reality headset through OpenXR, the Khronos Group standard interface that connects programs with headsets. The headset shows the stereo pair of the model in a rectangular window in front of you: the left eye of the headset receives the image of the left eye of the model and the right eye of the headset receives the image of the right eye. The monitor of the computer still shows the photogrammetric window.

## Requirements

* A headset and its software, which includes an OpenXR runtime: the component from the headset manufacturer that receives the images from Digi3D.AI and sends them to the headset. Install the software of the headset (for example, Meta Quest Link) and set it as the active OpenXR runtime.
* The headset connected when the virtual reality session starts.
* A runtime that offers the `XR_KHR_opengl_enable` extension (delivery of OpenGL images) and whose minimum OpenGL version does not exceed the one of the OpenGL context that Digi3D.AI creates for the session. Digi3D.AI creates the OpenGL context for the virtual reality session with the highest OpenGL version in the range from 4.0 to 4.6, inclusive, that the graphics card driver supports, even if the photogrammetric window uses an earlier version. If the driver supports none of the OpenGL versions from 4.0 to 4.6, inclusive, Digi3D.AI uses the version of the photogrammetric window.
* A model whose sensor supports stereoscopy. If the sensor does not support it, Digi3D.AI displays the model monoscopically, whatever the stereo type.

The Digi3D.AI installer copies the OpenXR loader (`openxr_loader.dll`) and the `jsoncpp.dll` library, which this loader needs, to the installation folder.

## Choose the stereo type

1. Open the **Configuration** dialog and go to the **Photogrammetric window** category.
2. Choose **Virtual reality** in the **[Stereoscopy](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md)** list.
3. If you want to change the width of the window, its distance or the *passthrough* (the display of the headset's surroundings behind the window), change the options [Virtual reality window width (m)](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/ancho-de-la-ventana-de-realidad-virtual.md), [Virtual reality window distance (m)](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/distancia-a-la-ventana-de-realidad-virtual.md) and [Virtual reality passthrough](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/passthrough-en-realidad-virtual.md).
4. Click **OK**.
5. Connect the headset.
6. Open a model.

Digi3D.AI chooses the stereo type when it opens each photogrammetric window, so the change affects the windows that you open after you click **OK**. When a photogrammetric window opens with the **Virtual reality** stereo type, Digi3D.AI tries to start the virtual reality session if no other session is running. Put on the headset to see the window.

## What each screen shows

| Screen | Content |
| :--- | :--- |
| Headset | A rectangular window with the images of the two eyes of the model. The left eye of the headset sees the left-eye image and the right eye of the headset sees the right-eye image. |
| Monitor | The photogrammetric window, which shows the left-eye image. |

In the headset, the window has these characteristics:

* Its width is the value of the [Virtual reality window width (m)](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/ancho-de-la-ventana-de-realidad-virtual.md) option. Its height is that width multiplied by the height of the client area of the photogrammetric window and divided by the width of that area, both in pixels, so it keeps its aspect ratio. If you resize the photogrammetric window, Digi3D.AI recalculates the height of the window in the headset.
* Its center is at head height and at the distance of the [Virtual reality window distance (m)](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/distancia-a-la-ventana-de-realidad-virtual.md) option, in the horizontal direction the head faces when Digi3D.AI places the window. The side of the window that shows the image faces the position the head had at that moment.
* It stays in that position when you move your head. To place it in front of the head again, run [CENTER\_VR\_WINDOW](ordenes/c/centrar-ventana-rv.md).
* The image in the headset has the resolution of the area of the photogrammetric window. If that resolution exceeds the maximum that the runtime and OpenGL support, Digi3D.AI reduces the image while keeping its proportions.

Digi3D.AI places the window when the headset reports a valid head position and orientation for the first time after the session starts. Afterwards, it places the window again in the next frame that is drawn after you run CENTER\_VR\_WINDOW, if the position and the orientation of the head are valid in that frame; if they are not, the window keeps its previous placement. Before the first placement, and while the runtime does not request frames to be drawn, the headset does not show the window.

Changes to the width and the distance, whether made in the **Configuration** dialog or with the [VR\_WINDOW\_WIDTH](ordenes/a/ancho-ventana-rv.md) and [VR\_WINDOW\_DISTANCE](ordenes/d/distancia-ventana-rv.md) commands, are applied to the running session in the next frame. Digi3D.AI measures the distance from the head position recorded when the window was placed, not from its current position.

## Passthrough

If the [Virtual reality passthrough](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/passthrough-en-realidad-virtual.md) option is turned on and the runtime offers the `ALPHA_BLEND` environment blend mode, the window is shown over the image of the surroundings that the runtime composes, for example the image from the cameras of the headset. In the other cases, Digi3D.AI uses the opaque mode (`OPAQUE`) or, if the runtime does not offer it, the first mode that the runtime offers, and the window is shown over the background of the headset. With Meta Quest Link, the runtime does not offer `ALPHA_BLEND`, so passthrough does not work and the window appears over the background of the headset.

## Start and end the session

* **Automatic start**: Digi3D.AI tries to start the virtual reality session every time a photogrammetric window opens with the **Virtual reality** stereo type. If no other session is running and Digi3D.AI cannot start the session, the photogrammetric window still opens and Digi3D.AI shows a notice with the reason.
* **Start with a command**: [START\_VR\_SESSION](ordenes/i/iniciar-sesion-rv.md) starts the session of the active photogrammetric window. Use it after connecting the headset or when the session has ended.
* **End**: the session ends when the photogrammetric window that started it is closed, or when the OpenXR runtime ends it or fails. In the second case, Digi3D.AI shows a notice with the reason. No command ends the session without closing the window.
* **One session per process**: each Digi3D.AI process has at most one virtual reality session. If you open a second photogrammetric window with this stereo type while a session is running, the second window does not start any session and shows no notice. If you run START\_VR\_SESSION in it, Digi3D.AI shows the notice “A virtual reality session is already running.”. To make the session show the second window, close the window that has the session and run START\_VR\_SESSION in the second one.
* **Pending close**: if you try to start a session while the runtime is still closing the previous session, Digi3D.AI shows the notice “The OpenXR runtime has not finished closing the previous virtual reality session. Try again in a few seconds.”.

## Notices

Digi3D.AI shows the notices of the virtual reality session in a warning balloon with the title “Virtual reality”. In the messages of the table, *detail* is a text in English that indicates the OpenXR call that failed or the reason for the failure.

| Message | Cause and solution |
| :--- | :--- |
| The virtual reality session could not be started because no OpenXR runtime is available (*detail*). Install the software of the headset (for example, Meta Quest Link), set it as the active OpenXR runtime and run the START\_VR\_SESSION command. | Digi3D.AI cannot load `openxr_loader.dll`, or OpenXR reports that no runtime is available, or the runtime fails when it lists its extensions or when it creates the OpenXR instance. Install the software of the headset, set it as the active OpenXR runtime and run START\_VR\_SESSION |
| The virtual reality session could not be started because the OpenXR runtime has no headset available (*detail*). Connect the headset and run the START\_VR\_SESSION command. | The OpenXR runtime finds no headset. Connect the headset and run START\_VR\_SESSION |
| The virtual reality session could not be started (*detail*). | The session fails for another reason; for example, the runtime does not offer the `XR_KHR_opengl_enable` extension, requires a higher OpenGL version than the one of the context that Digi3D.AI creates for the session, does not offer a compatible image format or does not offer a reference space. The *detail* text indicates the call that failed |
| The OpenXR runtime has not finished closing the previous virtual reality session. Try again in a few seconds. | A previous close is still in progress. Wait a few seconds and run START\_VR\_SESSION |
| A virtual reality session is already running. | You run START\_VR\_SESSION while a session is running, in the same window or in another one. Digi3D.AI does not show this notice when a window opens |
| The active photogrammetric window does not use the “Virtual reality” stereo type. | You run START\_VR\_SESSION in a window that does not use this stereo type. Choose **Virtual reality** in the [Stereoscopy](../cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md) option and open another photogrammetric window |
| The OpenXR runtime ended the virtual reality session (*detail*). | The runtime changed the state of the session to `EXITING` or `LOSS_PENDING`, or reported the loss of the OpenXR instance, without Digi3D.AI requesting that the session end. Check the software of the headset and run START\_VR\_SESSION |
| The OpenXR runtime did not finish the pending frame wait within 3 seconds after the session entered the STOPPING state. The virtual reality session has ended. | After the session entered the `STOPPING` state, the frame wait of the runtime did not return within 3 seconds and Digi3D.AI ended the session. Run START\_VR\_SESSION when the runtime has finished closing the session |
| The virtual reality session ended because of an error: *detail* | An OpenXR call failed, or an exception occurred, while processing the events or the frames of the session. Run START\_VR\_SESSION |

## Commands

| Command | Function |
| :--- | :--- |
| [START\_VR\_SESSION](ordenes/i/iniciar-sesion-rv.md) | Starts the virtual reality session of the active photogrammetric window. |
| [CENTER\_VR\_WINDOW](ordenes/c/centrar-ventana-rv.md) | Requests that the window be placed in front of the head. |
| [VR\_WINDOW\_WIDTH](ordenes/a/ancho-ventana-rv.md) | Sets or shows the width of the window in meters. |
| [VR\_WINDOW\_DISTANCE](ordenes/d/distancia-ventana-rv.md) | Sets or shows the distance to the window in meters. |
