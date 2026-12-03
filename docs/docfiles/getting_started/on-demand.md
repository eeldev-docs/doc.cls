---
sidebar_position: 5
description: Show the loading screen on demand from any Blueprint with a world context.
---

# Show on Demand

You can show the loading screen on demand from any Blueprint that has a world context, without implementing any interface. There are two ways:

- **Show Loading Screen** and **Hide Loading Screen**: the simplest way, for one thing at a time, for example a cinematic.
- **Create Loading Screen Process Task**: for several things at once. The loading screen stays up until every task is done, and each task can report its own status text and progress.

## Show and Hide Loading Screen
Call **Show Loading Screen** with a reason. The loading screen stays up until **Hide Loading Screen** is called, also across map changes.

- **Is Loading Screen Manually Shown** on the Loading Screen Manager is true in between.
- Calling **Show Loading Screen** again only changes the reason. One call to **Hide Loading Screen** is enough.
- **Show Loading Screen** also works on [blocked maps](/docfiles/concepts/how-it-works#blocked-maps).
- To start something when the loading screen has completely gone, bind **On Loading Screen Fully Hidden** on the Loading Screen Manager. It fires after the fade out.

### Blueprint example

With Common Loading Screen enabled in UE 5.8, extract the Actor Blueprint into `Content/Documentation` and place **BP_LoadingScreenExamples** in a level. [Download the example Blueprint](/downloads/loading-screen-blueprint-examples-ue58.zip).

Open its **Event Graph**. **Event BeginPlay** calls **Show Loading Screen** with the reason `Preparing the scene`. After a two-second **Delay**, **Hide Loading Screen** releases the manual request. In your own graph, call **Hide Loading Screen** when the work finishes.

## Loading Screen Process Task
Call **Create Loading Screen Process Task** with a reason. The loading screen is shown until you call **Unregister** on the returned task.

## Player Controller Example
- This example shows the loading screen for 4 seconds, called from the Player Controller Blueprint.

![Create Loading Screen Process Task](/img/on-demand.png)

:::warning
The plugin keeps the task alive until you call **Unregister** on it, or until the object that created it is destroyed. If you never call **Unregister**, the loading screen can stay up, unless you set a timeout as described below.
:::

## Making the task stop by itself
Expand the advanced pins on **Create Loading Screen Process Task** to make sure a task can't keep the loading screen up forever:

- **Timeout Seconds**: the task is unregistered after this many seconds. `0` means no timeout, which is the default.
- **Unregister With Context Object**: the task is unregistered when the object that created it is destroyed, for example an Actor that is removed during a level change. On by default. Turn it off for a task that must survive a level change, for example one created by the Game Instance.

When a task expires, the plugin unregisters it and logs a warning with the reason of the task. Use **Is Expired** on the task to check it yourself.

A task without a timeout that has kept the loading screen up for more than 60 seconds logs a warning, so a forgotten **Unregister** is easy to find.

## Status text and progress
This example sets a timeout of 30 seconds, reports a status text and progress on the task, and unregisters it when the work is done.

![A task with a timeout, status text and progress](/img/bp-on-demand-task.webp)

## Updating Reason
- You can update the loading screen reason at any time with **Set Show Loading Screen Reason** on the task.

![Set Show Loading Screen Reason](/img/on-demand-reason.png)

## The Result
![The loading screen in PIE](/img/on-demand-1.png)

![The result](/img/on-demand-2.png)
