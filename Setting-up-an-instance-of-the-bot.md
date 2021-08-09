# Required Files

### Card image files
All card graphics should be in *.png format with a suggested size of around 150x200px. They should be placed in src_imgs

### Backgrounds
Backgrounds should be in *.png format with a size of 1920x1080px. They also need to be placed in src_imgs. Two may be supplied, named differently, One, of the two should be named ‘Background.png’, and will be used as the background. The other should be ‘Player_Background.png’, and is used for the background displayed to individual players.

# Setting up the bot from your game code
After your initial require, a NEW instance needs to be made of the game. This is done via the standard class importing syntax `const game = new game`.
> Each time a new game starts, a new instance should be made, as instances, while able to process calls from multiple sources, can only ‘see’ one game at a time, meaning variables and game data.
By default, game logic should be put into ‘gameLogic.js’, as it is currently referenced internally, however, it is planned to be able to specify a new path soon. In this file, as well as the require, it also needs some exports, so that pieces of baked-in game logic, such as the chosen rendering engine, can see what to render automatically. The required exports are: 
    game:game,
    card:card,
    pile:pile,
    player:player,
    elementsToRender:elementsToRender 