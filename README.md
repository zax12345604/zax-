# Happy Image

Happy Image is a desktop photo editor built with Java and Processing. Open several photos at once, adjust light and color, and combine pictures, text and brush strokes on separate layers.

![Happy Image showing a Sydney Harbour postcard with a soft border, a title and five layers](docs/editor.png)

## Run the editor

1. Install [Processing 4](https://processing.org/download/) and select **Java** mode.
2. Clone this repository or download the ZIP and extract it.
3. Open `HappyImage/HappyImage.pde` in Processing. Keep the Java files and the `data` folder beside the sketch.
4. Click **Run**. The editor loads the original Circular Quay photo.

Tested on Windows with Processing 4.5.8. No extra libraries are required.

## Make the postcard

Use the sample photo to recreate the soft frame in the screenshot. Click any slider value to type a number, then choose **Apply**.

1. **Crop the scene.** Choose **Crop → Free**, click the width value and enter `2080 × 780` pixels. Click **Set size**, drag the box to the bottom left and press **Enter**.
2. **Balance the colors.** In **Adjust**, set Brightness to `4`, Contrast to `-8`, Saturation to `-6`, Warmth to `-10` and Sharpen to `12`. Leave Blur at `0`.
3. **Save the sharp photo.** In **Resize**, set Scale to `75%` and click **Resize**. Export the result as `Harbour.png`.
4. **Make the frame.** Set Blur to `65`. Choose **Layers → + Image**, select `Harbour.png` and click **Add layers**. Set **Layer scale** to `92%` and click **Center layer**. The blurred photo now shows around the edges.
5. **Add the details.** In **Text**, type “Sydney”, choose **Serif** and set Size to `10%`. Use **More colors** to enter `#FFF6DA`, then place the title beside the station sign. Click **Add text**. Choose **Layers → + Blank** and draw a gold underline with the brush.
6. **Compare and export.** Hold **B** to see the original. Release it and export the finished postcard as `Sydney.png`.

## Editing tools

| Tool | What you can do |
| --- | --- |
| Open images | Browse folders, search by name, enlarge previews and open multiple photos. Each photo keeps its own edit history. |
| Adjust and Looks | Try eight presets, check the histogram, or fine-tune six settings with sliders, number fields and one-step buttons. |
| Crop, Rotate and Resize | Enter exact dimensions, keep the original aspect ratio, straighten an image, flip it or change its size. |
| Text | Pick a font style, size and color. Toggle the shadow, then drag the title into place. |
| Layers | Add pictures or blank layers above a locked transparent background. Draw, move, scale, reorder, hide or change opacity. |

**Open images** starts a separate edit. **Layers → + Image** places a picture on top of the current one. Each layer has its own `PGraphics` canvas, so brush strokes affect only the selected layer.

## Files and export

- **Open** JPEG, PNG, BMP or GIF. Only the first frame of a GIF is loaded.
- **Export** PNG to keep transparency or JPEG to fill transparent areas with white.
- **Save before closing.** Export combines visible layers into one image. Reopening that file gives you a flat picture without the original layer stack or undo history.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl+O` / `Ctrl+S` | Open images / export the current image |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `←` / `→` | Switch between open photos |
| Hold `B` | Compare with the original |
| `0` | Fit the photo to the canvas |
| `Enter` / `Esc` | Apply / cancel a pending edit |

## Troubleshooting

If the sample is missing, check that `HappyImage/data/Circular Quay.jpg` is present. If you closed all photos, click **Reopen sample**. For a large image, try closing other photos or opening a smaller copy.

To report a bug, include your operating system, Processing version and the steps that reproduce it. Use the bundled sample when possible.

## Acknowledgement

OpenAI Codex generated the Processing sketch and Java code and helped with testing and documentation.
