# Stereoscopy
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 8b5f4755f6a0ab695d3bfcc155cb879c1f896c49 -->

The “Stereoscopy” section controls how the main window displays the two images in a pair (a pair consists of two
images of the same terrain, one for each eye).

## Layout

Choose an option under “Layout”.

| Option | How the images are displayed |
|---|---|
| “Monoscopic” (default) | A single image fills the entire image area |
| “Horizontal split” | The left eye's image is in the left half and the right eye's image is in the right half, each compressed horizontally to half its width |
| “Stereoscope” | The left eye's image is in the left half and the right eye's image is in the right half, without compression |
| “Vertical split” | The left eye's image is in the lower strip and the right eye's image is in the upper strip |
| “Anaglyph” | Both fill the entire image area, each in its own color channels; viewed with red and cyan anaglyph glasses |

The layout applies immediately and is used when StereoSat starts. While the
[“SBS Stereo”](../pestana-inicio/vision-estereoscopica.md) window (side-by-side glasses) is open, the main
window shows a single image.

## North in upper half

When forming a pair, StereoSat rotates the images so that the displacement between the two views of the same
point, which produces depth, is horizontal on the screen. This rotation can leave north pointing into the lower half.

If you enable “North in upper half” and north points downward, StereoSat rotates both images 180° and swaps which image each eye sees, so that
depth remains correct. The option is off by default. The “North in upper
half” command (`north_in_upper_half`) turns it on and off from the [command
box](../cuadro-de-comandos.md).
