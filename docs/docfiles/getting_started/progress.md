---
sidebar_position: 8
description: Show how far the loading has come, for example with a progress bar.
---

# Loading Progress

Anything that keeps the loading screen up can report how far it has come, as a value from `0` to `1`. The manager combines the values, and your widget reads the total with **Get Loading Progress** on the Loading Screen Manager.

## Reading the progress in the widget
Call **Get Loading Progress** on the Loading Screen Manager, for example in a binding on a Progress Bar.

- It returns a value from `0` to `1` while something reports progress.
- It returns `-1` when nothing reports progress. Show a throbber instead of a progress bar in that case.
- It never goes backwards while the loading screen is shown, so the bar doesn't jump back when a new task starts.
- It is set to `1` when nothing needs the loading screen anymore, for example during **Additional Hold Time**.
- It is set back to `-1` when the loading screen is hidden.
- With **Progress Smoothing** in Project Settings, the bar glides up to a new value instead of jumping. Decreases still jump.

When several objects report progress, the total is their average.

This example hides the Progress Bar while nothing reports progress. Call it from your widget, for example on **Event Tick**.

![Updating a Progress Bar and hiding it when nothing reports progress](/img/bp-progress-bar.webp)

## Automatic progress
Turn on **Automatic Progress** in Project Settings to get a progress value without any code when a map is loaded. It is made up of three parts:

| Part | Share | Measures |
|---|---|---|
| Map | 50% | The map being loaded. During seamless travel it follows the async load when the engine reports it. |
| Streaming levels | 30% | How many streaming levels have loaded and become visible. |
| Shaders | 20% | How many shaders from the shader pipeline cache have been precompiled. |

- It is not used for blocked maps, or for a loading screen shown without a map load.
- With [Open Level Async](/docfiles/getting_started/open-level-async), the map part follows the real loading of the map package.
- It starts at `0` and counts as one reporter. Anything else that reports progress is averaged with it.
- The loading screen does not wait for shaders to finish. If it is hidden earlier, the progress goes to `1` at that point.

## Reacting to changes
Instead of reading the value every frame, bind **On Loading Progress Changed** on the Loading Screen Manager. It fires with the new value each time the progress changes, also when it is set to `1` and back to `-1`.

## Reporting progress from a task
Call **Set Progress** on a [Loading Process Task](/docfiles/getting_started/on-demand) while it works. A task that never calls **Set Progress** is not counted.

```cpp
ULoadingProcessTask* Task = ULoadingProcessTask::CreateLoadingScreenProcessTask(this, TEXT("Loading save game"));
Task->SetProgress(0.5f);
```

## Reporting progress from the interface
Implement **Get Loading Progress** in the Loading Process Interface on the Game State, a Player Controller, one of their components or a [Watcher](/docfiles/getting_started/watchers). Return true and set **Out Progress** to report a value. Return false to not be counted.

```cpp
virtual bool GetLoadingProgress(float& OutProgress) const override
{
	OutProgress = static_cast<float>(NumLoaded) / NumToLoad;
	return true;
}
```

:::info
The progress is updated each frame while the game thread is running. A map that loads with **Open Level** blocks the game thread, so the value stands still during the map load itself, also with **Automatic Progress**. Use the progress for what happens after the map has loaded, for example streaming, data from a server or spawning. To get real progress during the map load too, open the map with [Open Level Async](/docfiles/getting_started/open-level-async).
:::
