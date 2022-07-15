Infinite Mario Bros (IMB) uses an engine that abstracts most of its code like most games.
The authors of the [JS port](https://github.com/OpenHTML5Games/games-mirror/tree/gh-pages/dist/mariohtml5) created the game engine, which is available with the game.
The engine was not modified for these studies since it provided everything they needed.
The use of the game engine is not restricted to IMB since it is generic enough to develop other similar web games.

The game's code is separated from the engine, which can be distinguished by the class names since the engine's classes belong to the *Engine* prototype, which acts as an abstract class.
Before the first study phase began, the game's code was refactored by transforming the prototypes into JS classes, simplifying the reading, editing, and extension into new types to create new behaviors.

Regarding the game itself, it is divided into six states, each representing a different stage of the game:
- **Loading**, where everything, from sprites to audio clips, is loaded into memory;
- **Title**, which shows the name and an image of the game;
- **Map** represents the world's map, where players can navigate and access distinct levels;
- **Win**, reached by completing the game's seven worlds, showing a victory screen when it happens;
- **Level**, where players can play the game by controlling a character, Mario, collecting items, and killing enemies;
- **Lose**, when the players lose their lives, showing a game over screen.

<p align="center">
<img alt="StatesIMB" src="https://user-images.githubusercontent.com/36743339/179201284-e0d8931e-6b0f-458d-88bc-bd1ba59a8359.png"/>
</p>

During the **Level** state, several elements are rendered on the screen and can be used by players to reach the ending or score more points.
There are three major classes of these elements in the game: the (i) **LevelRenderer**, the (ii) **BackgroundRenderer**, and the (iii) **NotchSprite**.
The classes extending the NotchSprite represent game sprites and can be used in the adaptations.
For example, in this thesis' first study, the number of enemies, coins, and powerups (fire flowers and mushrooms) were adapted to create levels with different elements' configurations.

<p align="center">
<img alt="Drawable" src="https://user-images.githubusercontent.com/36743339/179201288-f6a1c4ba-9c98-4693-9ac4-65827f41c981.png"/>
</p>



