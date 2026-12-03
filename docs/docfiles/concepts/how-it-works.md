---
sidebar_position: 1
description: The checks the Loading Screen Manager makes every frame to decide whether the loading screen is shown.
---

# When the Loading Screen Is Shown

The **Loading Screen Manager** is a Game Instance Subsystem. Every frame it asks a list of questions, in order. The first one that says "show" wins, and its answer becomes the [reason](/docfiles/getting_started/reason) for the loading screen.

## The checks, in order
1. **Force Visible** (or `CommonLoadingScreen.AlwaysShow`) is on.
2. [Show Loading Screen](/docfiles/getting_started/on-demand#show-and-hide-loading-screen) has been called and **Hide Loading Screen** has not.
3. [Open Level Async](/docfiles/getting_started/open-level-async) is loading a map, unless the map is blocked.
4. There is no world yet, or the Game State has not replicated.
5. A map is being loaded.
6. There is a pending travel.
7. The game is connecting to a server.
8. The world has not begun play.
9. The game is in seamless travel.
10. The **Game State** or one of its components returns true from **Should Show Loading Screen**.
11. A registered loading process returns true, for example a task from [Create Loading Screen Process Task](/docfiles/getting_started/on-demand).
12. A local **Player Controller** or one of its components returns true from **Should Show Loading Screen**.
13. A [Watcher](/docfiles/getting_started/watchers) returns true from **Should Show Loading Screen**.
14. The World Partition cells around the player have not loaded yet. See [World Partition](#world-partition).
15. No local Player Controller exists yet. In split screen, every local player must have one.

If nothing asks for the loading screen, the reason becomes `(nothing wants to show it anymore)`.

## Blocked maps
Maps in **Blocked Map Names** or **Blocked Maps** never show a loading screen on their own. While a blocked map is loaded, travelled to or played, checks 4 to 9, 14 and 15 are skipped. This works the same for **Open Level**, server travel and seamless travel.

Your own code can still show the loading screen on a blocked map. **Show Loading Screen**, tasks, the Game State, Player Controllers and Watchers (checks 1, 2 and 10 to 13) are still asked. When none of them asks for it, the reason says that the map is blocked.

A map can be entered by name, for example `MainMenu`, or by its full path, for example `/Game/Maps/MainMenu`. Use the full path when two maps in different folders have the same name.

The checks are also made while the game is paused.

## World Partition
In a World Partition world, the loading screen stays up until the cells around the streaming sources have loaded, usually the cells around the player. Without it, the loading screen could go away before the ground under the player exists.

- Turn it off with **Wait For World Partition Streaming** in Project Settings. It is on by default.
- **World Partition Timeout** is the longest it waits. When it runs out, a warning is logged and the loading screen is hidden anyway. `0` waits forever.
- It only keeps a loading screen up that is already shown. It never shows the loading screen by itself when cells stream in during play.
- It requires Unreal Engine 5.2 or newer. Other worlds are not affected.

## Holding the loading screen up
When nothing needs the loading screen anymore, it stays up for **Additional Hold Time** more, so texture streaming can catch up. The world is rendered behind the loading screen during this time. The **On Show Loading Screen Additional Secs Triggered** event fires with `true` when the hold starts, and with `false` when the loading screen is hidden.

With **Minimum Display Time** set, the loading screen also stays up until it has been visible for at least that long. This keeps a very short load from flashing the loading screen for a single frame. The two times don't add up: the loading screen is hidden when both have passed.

The hold time and the minimum display time do not apply:
- In the editor, unless **Hold Time Even in Editor** is on.
- On blocked maps, or when travelling to one.

### Waiting for streaming instead of a fixed time
Turn on **Wait For Streaming Instead Of Hold Time** to replace the fixed **Additional Hold Time** with waiting until the work is actually done:

- **Wait For Texture Streaming** waits until the texture streaming system has no pending requests.
- **Wait For Shader Precompiling** waits until the shader pipeline cache has no precompiles left.
- **Max Streaming Wait** is the longest it waits, so the loading screen can never get stuck.

The loading screen is hidden when both have been idle for a short moment. **Minimum Display Time** still applies, and **On Show Loading Screen Additional Secs Triggered** fires in the same way.

## Waiting for a key press
With **Wait For Key Press** on, the loading screen stays up after a map has loaded until the player presses a key, a mouse button or a gamepad button. It is the last thing that happens, after the hold time and minimum display time.

- It only applies when a map was loaded or travelled to, not to a loading screen shown on demand, and not on blocked maps.
- **Is Waiting For Key Press** is true while it waits, and **On Waiting For Key Press Changed** fires when it starts and stops. Use them to show a prompt in your widget. The [built-in loading screen](/docfiles/getting_started/built-in-loading-screen) shows **Key Press Text**.
- Call **Continue From Loading Screen** to continue from your own code. With **Key Press Mode** set to **Continue From Widget**, the loading screen doesn't take the mouse and gamepad, so a button in your widget can call it.
- With **Continue From Widget**, the plugin gives keyboard focus to your widget when the wait starts. Make the widget focusable, or set focus to a specific button with **Set Keyboard Focus**, so a gamepad can use it. In the built-in loading screen the continue button gets focus.
- Turn on **Show Mouse Cursor While Waiting** to show the mouse cursor and switch to UI only input during the wait, so your buttons can be clicked. **Input Mode After Waiting** sets the input mode when the wait ends, and the cursor goes back to what it was.
- A key that was held down before the wait started does not count, and neither does the console key.
- If something asks for the loading screen again during the wait, the wait starts over when it is done.
- The world keeps running while the player waits. Turn on **Pause Game While Waiting** to pause the game during the wait. Only the server or a standalone game can pause, so in a multiplayer game the world keeps running on clients.

This example reacts when the wait starts and stops, and continues from your own code if the loading screen is waiting.

![Reacting to the wait and continuing from code](/img/bp-key-press.png)

In a widget, connect a button's **On Clicked** to the same call. This example continues from a custom event, which shows the call on its own.

![Calling Continue From Loading Screen from an event](/img/bp-continue-from-widget.png)

## Fading in
With **Fade In Duration** set, the widget fades in over that many seconds, with the world still rendered behind it.

Loading a map blocks the game thread, so the fade can't run. When a map starts loading the widget becomes fully visible at once. The fade is mainly seen during seamless travel and for loading screens shown on demand.

## Fading out
With **Fade Out Duration** set, the widget fades out over that many seconds instead of disappearing at once.

- The loading screen counts as hidden as soon as the fade starts. **On Loading Screen Visibility Changed Delegate** fires with `false`, input is no longer blocked and the world is rendered behind the widget.
- **Is Loading Screen Fading Out** is true until the widget has been removed.
- **On Loading Screen Fully Hidden** fires when the widget has been removed, after the fade out. Use it to start something that must not be covered by the loading screen, for example an intro cinematic. **Is Loading Screen Fully Hidden** returns the same state. Without a fade out, it fires right after the loading screen is hidden.
- If something asks for the loading screen again during the fade, the same widget becomes fully visible again instead of a new one being created.
- The plugin fades the whole widget with its render opacity. To play your own animation instead, bind **On Loading Screen Visibility Changed Delegate** in the widget and start the animation when it fires with `false`. Set the fade duration to the length of the animation.

## Different content for different maps
Add entries to **Map Overrides** to use another widget, movies, tips, images or music while a specific map loads. The override is picked from the map that is being loaded or travelled to when the loading screen is shown. See [Map Overrides](/docfiles/reference/settings#map-overrides).

## While the loading screen is shown
- The widget is added to the game viewport with **Z Order**. The default widget is loaded once when the game starts, so the first loading screen doesn't hitch.
- All keyboard, mouse and gamepad input is blocked. Input is not blocked in the editor. In builds other than Shipping, the console keys and typing in an open console still work, so you can run commands. The console may be drawn behind the loading screen widget.
- The shader pipeline cache compiles in fast mode, and the hitch detector is paused.
- **On Loading Screen Visibility Changed Delegate** fires with `true` when it is shown and `false` when it is hidden.
- A garbage collection runs just before the loading screen is hidden.

This example reacts when the loading screen is shown and hidden.

![Reacting when the loading screen is shown and hidden](/img/bp-visibility-changed.png)

## Keeping the widget animated while a map loads
Loading a map with **Open Level** blocks the game thread, so the widget stops animating until the map has loaded. Turn on **Use Movie Player During Load Map** to show the widget with Unreal's Movie Player during the load instead. The Movie Player draws it on its own thread, so animations keep playing.

- UMG widgets are not thread safe, so the [built-in loading screen](/docfiles/getting_started/built-in-loading-screen) is shown by the Movie Player instead of your **Loading Screen Widget**. Your widget is shown again when the map has loaded.
- Turn on **Allow Widget On Movie Player Thread** to use your own widget anyway. A second instance of it is then created for the Movie Player. Keep it simple, without bindings, animations or Blueprint **Tick**, since it is drawn outside the game thread.
- [Open Level Async](/docfiles/getting_started/open-level-async) keeps your own widget animated without the Movie Player.
- It is only used in a packaged or standalone game, never in the editor.
- It is not used for blocked maps or during seamless travel, which doesn't block the game thread. Loading screen movies are not played for blocked maps either.
- A widget, movies or images from **Map Overrides** are used for the map being loaded.

## Map events
The Loading Screen Manager also forwards these events, which you can bind in Blueprint:

| Event | When |
|---|---|
| On Pre Load Map Triggered | A map starts loading. Gives the map name. |
| On Post Load Map Triggered | The map has finished loading. |
| On Seamless Travel Start | Seamless travel to a map starts. Gives the map name. |

![Binding the map events](/img/bp-map-events.webp)

## Turning it off for testing
Start the game with `-NoLoadingScreen` on the command line to never show the loading screen. This works in all builds except Shipping.
