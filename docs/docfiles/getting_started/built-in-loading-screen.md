---
sidebar_position: 10
description: Use the built-in loading screen with ready-made layouts, spinners and color themes, without creating a widget.
---

# Built-in Loading Screen

The plugin has a ready-made loading screen, so you don't have to create a widget. It is used when **Loading Screen Widget** in Project Settings is empty. Set a widget there, or one in [Map Overrides](/docfiles/reference/settings#map-overrides), to use your own instead.

The settings are under **Built-in Loading Screen** in Project Settings.

## Layouts
| Layout | What is shown |
|---|---|
| `Classic` | Logo and title in the top left corner, with the tip, status, spinner and progress bar along the bottom. |
| `Center` | Everything centered on the screen. |
| `Letterbox` | Logo and title in a band at the top, the rest in a band at the bottom. |
| `Sidebar` | Everything in a panel on the left side. |
| `Minimal` | Only the status and spinner in the bottom right corner. |
| `Card` | Everything in a centered panel. |
| `Bottom Bar` | The tip, status and spinner in a band along the bottom, with the rest of the screen free. |

## Spinners
| Spinner | Description |
|---|---|
| `None` | No spinner. |
| `Ring` | Dots spinning in a circle. |
| `Throbber` | A row of pulsing pieces. |
| `Blocks` | Bouncing blocks. |
| `Bars` | Bars that grow and shrink. |
| `Image` | Your own Texture 2D, set in **Spinner Image**, rotating. `Ring` is used if the image is not set. |
| `Dots` | Dots that pulse one after another. |
| `Line` | A line that moves back and forth, without a percentage. |

## Color themes
Choose `Dark`, `Light`, `Cinematic` or `Midnight`. With `Custom` you set the background, panel, text and accent colors yourself.

## Content
- **Title** and **Logo** are optional.
- **Map Name** and **Map Description** come from the Map Override of the map being loaded, when **Show Map Info** is on.
- The **status text** is `Loading...` by default. See [Status Text](/docfiles/getting_started/reason#status-text) for how to show what the game is doing, or your own text.
- **Tips** come from [Tips](/docfiles/getting_started/tips-slideshow-music#tips).
- The **progress bar** and percentage are shown while something reports progress. Turn on [Automatic Progress](/docfiles/getting_started/progress#automatic-progress) to get progress without code.
- A [slideshow](/docfiles/getting_started/tips-slideshow-music#slideshow) replaces the background color.
- With **Key Press Mode** set to **Continue From Widget**, the whole screen is a button, so a click continues. The button gets keyboard focus while waiting, so it can be pressed with a gamepad or the keyboard too. **Key Press Icon** and **Gamepad Key Press Icon** are shown next to the status text while waiting.

This example prints the map name and description of the loading map's Map Override. In a widget, bind the same two functions to a Text block instead of using **Print Text**.

![Reading the map name and description](/img/bp-map-info.png)

The built-in loading screen is also used when your **Loading Screen Widget** can't be loaded, and by the Movie Player while a map loads, unless **Allow Widget On Movie Player Thread** is on.

The logo and spinner image must be included in your packaged build, in the same way as the images for the slideshow.

## Example: pause on arrival and continue from a widget

[Download the UE 5.8 example widget](/downloads/loading-screen-continue-widget-ue58.zip). Extract the asset into `Content/Documentation` in a project with Common Loading Screen enabled.

1. In the plugin settings, set **Loading Screen Widget** to **WBP_LoadingScreenCommitExamples**. Enable **Wait For Key Press**, select **Continue From Widget**, and enable **Show Mouse Cursor While Waiting** and **Pause Game While Waiting**.
2. Under **Map Overrides**, select the destination map and enter a display name and description. The widget reads both from the Loading Screen Manager on **Event Construct** and displays them above the button.
3. Open the map in a standalone game. When loading finishes, the screen stays visible and gameplay pauses. Click **Continue**. The button's **On Clicked** event calls **Continue If Waiting**, which checks **Is Waiting for Key Press** before calling **Continue from Loading Screen**. The manager releases the wait and any pause it applied. In multiplayer, only the server can pause the game.

![Event Construct sets the map title, description, and Continue label. Clicking the button calls Continue If Waiting.](/img/bp-map-override-continue-widget.png)

To try full-path matching, give two maps with the same asset name in different folders different display names in **Map Overrides**. Open each map and check its title in the widget. Then enter the full package path of one map in **Blocked Map Names**, for example `/Game/Tutorial/Lobby`. Automatic loading skips the screen for that map. The other Lobby still shows its own title.
