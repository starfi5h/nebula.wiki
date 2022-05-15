# Features

## Extra functions

### Lobby
![lobby](https://user-images.githubusercontent.com/50672801/167524274-16137d40-b82c-46a4-a89b-0638612bc4be.gif)  
When a player first time joining the multiplayer game, he can choose which planet to start.  
Click on any star to bring up the solar system preview. From there click on any planet to bring up its details.  
By clicking a planet again while having its detail panel open will set it as birth planet.  

### Chat system
![chat](https://user-images.githubusercontent.com/50672801/167531851-3e1fa1e1-90ef-43ea-9e49-3ba045468b50.jpg)  
A chat window to let players communicate or type in commands.  
Default hotkey `Alt + ~` to toggle, `Esc` to close.  See chat wiki page for commands and settings.

### Error copy & close button  
![error](https://user-images.githubusercontent.com/50672801/167530732-a5833b2a-2f8f-4985-80e1-bfb810621074.png)  
When an error occurs, it will show the currently running mods.  
User can click Copy button to copy and close the error message.  

## Shared resource

**- `Sync research progress`**  
Tech is shared between all players. Manual research by `MechaLab` still requires all items, only Hash contributed are added up and synced.  

**- `Sync milestone`**  
Record by the first player unlocks the milestone.  

**- `Sync soil` (optional)**  
The option can only be changed before the multiplayer game start.  
When enabled, all players will share a public pool of soil. Build actions will add/take soil from the public pool.  
When a player joins/leaves, he will bring/take his share of soil.  

**- `Sync UPS` (optional)**  
By enabling the option, the client will try to make the game run at the same speed of Host to prevent desync.  
When using with BulletTime mod, the support UPS can go up to 240, down to 0 (pause).  

## Limitation

**- `Save`**  
Because Clinet don't have the whole data, it can't save the game. Only Host is able to save.  

**- `Metadata`**  
Right now only Host can spend Metadata.  

**- `Milkway`**  
Milkway is not available in multiplayer game.  



# How Nebula work

Nebula uses Client-server architecture, syncs some of the game states.

## Mod data
The data of players is stored in `[saveName].server` in the same folder of game save.  
Client's key location is `[userName]\Documents\Dyson Sphere Program\player.key`  

## Dynamic loading/unloading data  
Because game save can be quite huge (>1GB), client will only request a small part of local data from the host. Global data will be synced by event trigger.  

**`PlanetFactory`**
- Load when client arrives on a new planet. 
- Unload when client leave the star system.  

**`DysonSphere`**
- Load when client arrives on a new star system, or change view star in `DysonEditor`.
- Unload when client leave the star system.  

**`PlanetData`**
- Load when client arrives on a new star system.  

## Detials
Here is a short list of what is currently implemented

- [x] Server / Client communication
- [x] Custom Multiplayer menu in-game
- [x] Custom Config settings in-game
- [x] Player Movement syncing 
- [x] Player VFX syncing (jetpack, torch, ...)
- [x] Player SFX syncing (footsteps sound, torch sound, ...)
- [x] Player mecha appearance syncing
- [x] Game Time syncing
- [x] Universe settings syncing
- [x] Client planet loading from server
- [x] Planet vegetation mining syncing
- [x] Planet resources syncing
- [x] Build preview syncing
- [x] Entity creation syncing
- [x] Entity desctruction syncing
- [x] Entity upgrade syncing
- [x] Dyson spheres syncing
- [x] Researches syncing
- [x] Factories statistics syncing
- [x] Containers inventory syncing
- [x] Building Interaction syncing
- [x] Belts syncing
- [x] Dropped items syncing
- [x] Interstellar Station syncing
- [x] Vessels position syncing
- [x] Foundation syncing (terrain deformation)
- [x] Server state persistence
- [ ] Power network syncing