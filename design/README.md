# Millefeuille UI mockup

`millefeuille.figcraft` is the source: a `Screens` page, a `Components` page and the `theme` colour variables.
The beetle stands in for the camera feed.

| Screen | When |
|---|---|
| 1 No camera | No camera detected at startup, or the camera was unplugged |
| 2 New collection | Just after `+` was pressed: an empty collection named by date and time is now the current one |
| 3 Main, count | Main screen, stack of N photos from the current focus, moving farther |
| 4 Main, range | Main screen, stack between a near and a far point |
| 5 Stack running | A stack is running; everything except Stop, Frame and Grid is locked |
| 6 Collection open | A collection was clicked in the bottom row: its photos, over the camera view |
| 7 Frame menu open | The Frame dropdown is open, with 1:1 selected |
| 8 Preset menu open | The exposure Preset dropdown is open; the current values match no preset, so it shows None |
| 9 Delete preset | The bin next to Preset was pressed |
| 10 Rename preset | A preset was double-clicked in the open dropdown: its name is now a text field |

## egui mapping

| Part | egui |
|---|---|
| Top bar, focus bar, collections row | Top and bottom panels |
| Controls | Right side panel, fixed at 300 px |
| Live view | Central panel, `Image` from a `TextureHandle` updated with each preview frame |
| Open collection | `Area` with a `Frame`, placed over the central panel's rect; a title, a close button and the photos |
| Frame | `ComboBox` over an enum of ratios |
| Grid | `Checkbox` |
| Frame rectangle and grid lines | `ui.painter_at(image_rect)`: translucent rectangles outside the frame, a stroked rectangle, four lines |
| Collections row | Horizontal `ScrollArea` of clickable entries, scrolled to the newest; `+` stays outside it, at the right |
| ISO, aperture, shutter | `ComboBox` |
| Preset | `ComboBox`; the `show_ui` closure holds a `selectable_label` per preset, a `separator()` and the Create `button` |
| Rename preset | `Response::double_clicked()` swaps the row's `selectable_label` for a `TextEdit::singleline` with focus; needs `.close_behavior(PopupCloseBehavior::CloseOnClickOutside)` on the `ComboBox` |
| Delete preset | `Button` with a bin icon, then a `Modal` to confirm |
| Count / Range, Small / Medium / Large | `selectable_value` |
| Photos | `DragValue` |
| Focus bar | Custom: `allocate_painter`, then lines, rectangles and a triangle |
| Collection photos | Vertical `ScrollArea` with a `horizontal_wrapped` row of `Image`s |
| Stack progress | `ProgressBar` under the button; when idle, `ui.allocate_space` of the same size |
| Locked controls | `ui.add_enabled_ui(false, ...)` |

The font is Ubuntu Light, egui's default. Copy the `theme` variables into `egui::Visuals`.

## Shortcuts

| Key | Action |
|---|---|
| Left / Right | Small focus step nearer / farther |
| Shift + Left / Right | Medium step |
| Ctrl + Left / Right | Large step |
| N / F | Set near / far |
| Ctrl + N | New collection |
| Space | Take one photo |
| Esc | Close the dialog or the open collection, or stop the running stack |

## Behaviour to settle in code

- A collection is a folder named `YYYY-MM-DD_HH-MM` under `output_dir` from the config. Create it on the first photo, so pressing `+` by mistake leaves nothing on disk.
- Keep two separate values: the current collection, where photos are saved (named in the top bar, marked `current` in the row), and the open one, an `Option` that is `None` at startup. Opening a collection never changes the current one.
- Clicking another entry shows that collection instead; the cross, Esc or clicking the same entry again closes it.
- Starting a stack closes the open collection.
- The layout stays the same while a stack runs: the inputs are disabled, Start stack becomes Stop in the same place, and the progress bar fills the space reserved under it.
- At startup there is no current collection: the first photo or stack creates one.
- A preset stores ISO, aperture and shutter, and is named after them until renamed. Keep the list in the config.
- Create saves the current values as a preset. Disable it when they already match one.
- The Preset dropdown shows the preset matching the current values, or None. The bin is disabled on None.
- A click in the list applies the preset and leaves the dropdown open, so a second click can start the rename. A click outside closes it.
- Enter or a click elsewhere saves the new name, Esc cancels. An empty name goes back to the automatic one.
- While a name is being typed, ignore the app shortcuts: Space, N, F and the arrows belong to the text field.
- Deleting a preset leaves the camera settings as they are.
- A preset may hold a value the current lens or camera mode doesn't offer: apply the others and leave that one unchanged.
- Two collections started in the same minute need a suffix, such as `_2`.
- Focus moves are relative, so the position is a count of moves made in the app. Turning the focus ring by hand invalidates it.
- The bar uses small steps as its unit. How many small steps make a medium or large one depends on the lens and must be calibrated; the mockup's 7 per medium step is an example.
- Range photo count: `ceil((far - near) / step) + 1`. Move back to near before the first photo.
- Load thumbnails in a background thread and keep them small; full-size photos would fill the texture memory.
- Preview capture can pause while a collection is open, since the container covers most of the view.
- The frame is the largest centred rectangle of the chosen ratio that fits in the camera image. It is only a guide: photos are saved uncropped.
- The grid divides the frame into thirds, or the whole image when Frame is None.
- Save the Frame and Grid choices in the config.
