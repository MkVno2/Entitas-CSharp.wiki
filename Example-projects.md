On this page you will find a collection of example projects built with Entitas and the [Unity](https://unity3d.com/). 

***
### Notice!
The Match One example is regularly updated when a new Entitas version is released and is always up-to-date, but many of the other examples on this page were created with old versions of Entitas and may require extensive refactoring to get running with the most recent version of Entitas. Please consult the [upgrade guide](https://github.com/sschmid/Entitas-CSharp/blob/master/EntitasUpgradeGuide.md) for help with this. It's also recommended to upgrade projects incrementally to avoid major compatibility problems.
***

## [» Match One (Entitas 1.4.1)](https://github.com/sschmid/Match-One)
<img align="right" src="https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Match-One.png" alt="Entitas-Match-One" height="240"> 

Simple CandyCrush-like game, except it's a match one. For an in-depth walkthrough of the project watch the [Unite Europe 2015 talk](https://www.youtube.com/watch?v=1wvMXur19M4), but please be aware that starting with Entitas [0.36](https://github.com/sschmid/Entitas-CSharp/releases/tag/0.36.0), **Pool** has been renamed to **Context**. So all mentions of the Pool in the video should now be interpreted as the Context when looking at the latest source code.

### Demonstrates
- Usage of Unity GameController to execute Entitas systems.
- How to use reactive systems to only process changed entities.
- Usage of EntityIndex for super fast entity access.
- How to use multiple contexts to reduce the memory footprint of each entity.

## [» RTS Template (Entitas 0.46.3)](https://github.com/ShadeSlider/Entitas-RTS-Template)
This project illustrates basic configuration management. Saving and loading configuration data through JSON. User input processing. Initializing entities from GameObjects in the scene, and much more!

## [» Shmup (Entitas 0.35.0)](https://github.com/sschmid/Entitas-Shmup)
<img align="right" src="https://github.com/sschmid/Entitas-CSharp/raw/develop/Readme/Images/Entitas-Shmup.png" alt="Entitas-Shmup" height="320">

A basic Shoot 'Em Up made with Entitas. Watch the [Unite Europe 2016 talk](https://www.youtube.com/watch?v=lNTaC-JWmdI) to get an in-depth demonstration of how it all works, but please be aware that starting with Entitas [0.36](https://github.com/sschmid/Entitas-CSharp/releases/tag/0.36.0), **Pool** has been renamed to **Context**. So all mentions of the Pool in the video now refer to the Context in the most recent version of Entitas. The [blueprints](https://github.com/sschmid/Entitas-CSharp/wiki/Entitas-Blueprints) demonstrated here have also been deprecated.

### Demonstrates
- Usage of Unity GameController to execute Entitas systems.
- How to use reactive systems to only process changed entities.
- Usage of EntityIndex for super fast entity access.
- How to use multiple contexts to reduce the memory footprint of each entity.
- How to integrate external logic like Unity Physics and Input with Entitas.
- Unity GameObject pooling.
- Test driven development (TDD) with Entitas.

## Other Entitas Examples

| [Endless-Runner-Entitas-ECS](https://github.com/RomanZhu/Endless-Runner-Entitas-ECS) | [Match-Line-Entitas-ECS](https://github.com/RomanZhu/Match-Line-Entitas-ECS) | [Entitas Tanks](https://github.com/cloudjubei/EntitasTanks) | [Entitas CSharp Example](https://github.com/sschmid/Entitas-CSharp-Example) |
|:---:|:---:|:---:|:---:|
| <img src="https://i.imgur.com/0SXy7iT.gif" height="245"> | <img src="https://camo.githubusercontent.com/02c172a35d3d8772ae856e48f51e7ad59f98d3a8/68747470733a2f2f692e696d6775722e636f6d2f5a6b495979475a2e6a7067" height="245"> | <img src="https://d2ujflorbtfzji.cloudfront.net/package-screenshot/90d74963-c307-4b95-9f96-f3c3dc1faf6a_scaled.jpg" width="245"> | <img src="https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/ExampleProject.png" width="245"> |
| Entitas 1.6.1 | Entitas 1.5.2 | Entitas 0.31.1 | Entitas 0.37.0 |


| [Entitas Pong](https://github.com/RivelloMultimediaConsulting/EntitasPong) | [Entitasteroids](https://github.com/mikecann/Entitasteroids) | [A Maze Boss](https://github.com/SvDvorak/AMazeBoss) | [Entitas 2D Roguelike](https://github.com/JamesMcMahon/entitas-2d-roguelike) |
|:---:|:---:|:---:|:---:|
| <img src="https://github.com/RivelloMultimediaConsulting/EntitasPong/raw/master/entitas_pong_screenshot.png" width="245"> | <img src="https://camo.githubusercontent.com/13ee108b44b988975f2758f28835f0aecea0aa20/687474703a2f2f7777772e6d696b6563616e6e2e636f2e756b2f77702d636f6e74656e742f75706c6f6164732f323031352f31312f323031352d31312d30395f30392d32322d35362e676966" width="245"> | <img src="https://thumbs.gfycat.com/NeglectedPhonyEnglishpointer-poster.jpg" alt="AMazeBoss" width="245"> | <img src="https://github.com/JamesMcMahon/entitas-2d-roguelike/blob/master/screenshot.gif" width="245"> |
| Entitas 0.42.3 | Entitas 0.31.1 | Entitas 0.24.2 | Entitas 0.28.2 |

| [Shmup AAA+](https://judelco.itch.io/shmup-aaa-plus) | [Match One Multiplayer](https://github.com/esterlus/Match-One-Multiplayer) |
|:---:|:---:|
| <img src="https://camo.githubusercontent.com/e6844dde1fc94fa3b3923276b4a050dafb7d0911/687474703a2f2f692e696d6775722e636f6d2f765a3164306c342e706e67" alt="Shmup AAA+" width="245"> | <img src="https://raw.githubusercontent.com/sschmid/Entitas-CSharp/develop/Readme/Images/Match-One.png" alt="Match One Multiplayer" width="245"> |
| Entitas 0.21.0 | Entitas 0.17.0 |
