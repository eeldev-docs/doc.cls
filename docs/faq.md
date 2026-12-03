---
sidebar_position: 4
sidebar_label: FAQ & Troubleshooting
description: Answers to common questions and problems with the CommonLoadingScreen plugin.
---

# FAQ & Troubleshooting

## The loading screen never goes away
Something is still asking for it. Turn on **Log Reason Every Frame** in Project Settings, or run `CommonLoadingScreen.LogLoadingScreenReasonEveryFrame 1` in the console, and the log shows the reason every frame. You can also show the reason in your widget, see [Displaying Reason](/docfiles/getting_started/reason).

Common causes:
- A **Should Show Loading Screen** function that still returns true.
- A task from **Create Loading Screen Process Task** that was never unregistered. The task keeps the loading screen up until you call **Unregister** on it. Set **Timeout Seconds** or **Unregister With Context Object** on the node to make it stop by itself, see [Show on Demand](/docfiles/getting_started/on-demand#making-the-task-stop-by-itself).
- **Minimum Display Time** or **Additional Hold Time** is set high.
- **Force Visible** is on in Project Settings.
- No local Player Controller exists yet. The loading screen stays up until at least one does, or until all of them do in split screen.
- **Show Loading Screen** was called without a matching **Hide Loading Screen**.
- World Partition is still streaming the cells around the player. The wait stops after **World Partition Timeout**.
- **Wait For Streaming Instead Of Hold Time** is on and texture streaming or shaders are still busy. The wait stops after **Max Streaming Wait**.

## I see the built-in loading screen instead of my widget
The plugin could not load the **Loading Screen Widget** set in Project Settings, and falls back to the [built-in loading screen](/docfiles/getting_started/built-in-loading-screen). Check that it is included in your packaged build. The log says which widget failed.

While a map loads with **Use Movie Player During Load Map** on, the built-in loading screen is shown on purpose, since UMG widgets are not thread safe on the Movie Player thread. Turn on **Allow Widget On Movie Player Thread** to show your widget there anyway.

## My widget freezes while the map loads
Loading a map blocks the game thread, so the widget can't animate. Open the map with [Open Level Async](/docfiles/getting_started/open-level-async) to load it in the background, or turn on **Use Movie Player During Load Map** in Project Settings. See [Keeping the widget animated](/docfiles/concepts/how-it-works#keeping-the-widget-animated-while-a-map-loads).

## Can I use the console while the loading screen is shown?
Yes, in all builds except Shipping. The console keys are not blocked, and neither is typing while the console is open. The console may be drawn behind the widget, but the commands still run.

## The loading screen behaves differently in the editor
The loading screen works in PIE, with a few differences:
- The extra hold time only applies when **Hold Time Even in Editor** is on. It is on by default.
- Input is not blocked while the loading screen is shown.
- The splash screen is never shown. Test it in a packaged or standalone game.
- **Use Movie Player During Load Map** has no effect.

## The splash screen does not show
- Check that **Disable Splash Screen** is off.
- The splash screen is only shown in a packaged or standalone game, never in the editor.
- With the **IMAGE** type, check that the image is a Texture 2D. The plugin's default image is used if none is set.

## The loading screen shows on my main menu
Add the map to **Blocked Maps** in Project Settings, or add its name to **Blocked Map Names**. In **Blocked Map Names**, enter the map's name, for example `MainMenu`, or its full path, for example `/Game/Maps/MainMenu`. See [Blocked maps](/docfiles/concepts/how-it-works#blocked-maps).

## Can I use a different loading screen for a specific map?
Yes. Add the map to **Map Overrides** in Project Settings and set the widget, movies, tips, images or music you want for it. See [Map Overrides](/docfiles/reference/settings#map-overrides).

## The loading screen flickers on short loads
Set **Minimum Display Time** so the loading screen stays up for a while once shown, and **Fade Out Duration** to fade it out smoothly.

## I get a warning about a legacy config section
Your `DefaultGame.ini` still has settings under `[/Script/CommonLoadingScreen.CommonLoadingScreenSettings]` from an older version. Move them to `[/Script/CommonLoadingSettings.CommonLoadingScreenSettings]` and remove the old section. See [Upgrading from older versions](/docfiles/reference/settings#upgrading-from-older-versions).

## Can I skip the loading screen while testing?
Start the game with `-NoLoadingScreen` on the command line. This works in all builds except Shipping.

## The player falls through the world after the loading screen
In a World Partition world the ground around the player may not have loaded yet. Make sure **Wait For World Partition Streaming** is on. It requires Unreal Engine 5.2 or newer. See [World Partition](/docfiles/concepts/how-it-works#world-partition).

## My movie never ends and the game hangs
That happened in older versions when the movies loop, can't be skipped and **Wait For Movies To Complete** is on. The setting is now ignored for that combination and a warning is logged. Turn off **Wait For Movies To Complete**, or make the movies skippable.

## The game keeps running while the player waits for a key press
Turn on **Pause Game While Waiting** in Project Settings. Only the server or a standalone game can pause, so clients in a multiplayer game keep running.

## Does the loading screen work on a dedicated server?
No loading screen is created on a dedicated server. Listen servers and clients show it as normal.
