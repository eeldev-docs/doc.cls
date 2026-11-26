---
title: Common Loading Screen 1.0.1
slug: 1-0-1
---

## General

- Fixed Common Loading Screen **settings** not updating in **Project Settings** on editor restart
- Fixed **hiding** the loading screen when running **multiple clients**/**multiplayer** in the editor
- Added a delegate callback that will fire when the loading screen Enters and Leaves the “**Show Loading Screen Additional Secs**” period

![Additional display time callback](./Screenshot-2022-05-18-014325.png)

![Additional display time Blueprint example](./Screenshot-2022-05-18-014205.png)

- Added custom loading screen text that can be set instead of using the **DebugReason**
  This way you don’t have to mix Debug messages and real messages

![Custom loading screen text node](./custom_text.png)

![Custom loading screen text example](./custom_text_2.png)
