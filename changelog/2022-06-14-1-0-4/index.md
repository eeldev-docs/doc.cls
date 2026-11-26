---
title: Common Loading Screen 1.0.4
slug: 1-0-4
---

## General

- Moved **CommonLoadingScreen** settings to it’s own module, existing **DefaultGame.ini** has to be updated to use the correct Settings

## DefaultGame.ini updates

Update DefaultGame.ini config section for the loading screen to use the new settings module

### Old

```ini
[/Script/CommonLoadingScreen.CommonLoadingScreenSettings]
CommonLoadingScreen.ShowLoadingScreenAdditionalSecs=3.000000
LogLoadingScreenHeartbeatInterval=2.000000
SplashScreenImage=/Game/testing_1.testing_1
```

### New

```ini
[/Script/CommonLoadingSettings.CommonLoadingScreenSettings]
CommonLoadingScreen.ShowLoadingScreenAdditionalSecs=3.000000
LogLoadingScreenHeartbeatInterval=2.000000
SplashScreenImage=/Game/testing_1.testing_1
```

- It’s now possible to customize the LOADING **Splash Screen** Text

![Custom splash text settings](./settings.png)

![Loading screen with custom text](./loading_game.png)

- Added 2 new events that are triggered when a new map is being loaded and has finished loading

![Map loading events](./Screenshot-2022-06-14-155825.png)

- Added a function to get the current map being loaded

![Current loading map example](./Screenshot-2022-06-14-155922.png)
