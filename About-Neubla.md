# Chat & Commnad
![3516479077bb8b2695ce9d2229d851f0](https://user-images.githubusercontent.com/50672801/167524496-56b5b6da-f343-4135-b719-6f4f1ae7edb8.jpg)

### Settings

### Commands

# Features

## Lobby
![lobby](https://user-images.githubusercontent.com/50672801/167524274-16137d40-b82c-46a4-a89b-0638612bc4be.gif)  
When a player first time joining the multiplayer game, he can choose which planet to start.    

## Shared resource

### Sync research progress  
Tech is shared between all players. Hash contribute by mecha lab will add up together on Host.  

### Sync milestone
Record by the first player unlocks the milestone.  

### Sync soil (optional)  
The option can only be changed before the multiplayer game start.  
When enabled, all players will share a public pool of soil. Build actions will add/take soil from the public pool.  
When a player joins/leaves, he will bring/take his share of soil.  

### Sync UPS (optional)  
By enabling the option, the client will try to make the game run at the same speed of Host to prevent desync.  
When using with BulletTime mod, the support UPS can go up to 240, down to 0 (pause).  

## Limit

### Save
Because Clinet don't have the whole data, it can't save the game. Only Host is able to save.  

### Metadata
Right now only Host can spend Metadata.  

### Milkway
Milkway is not available in multiplayer game.  



# Detail

Nebula uses Client-server architecture, syncs some of the game states.

## Dynamic loading/unloading data  
Because game save can be quite huge (>1GB), client will only request a small part of local data from the host. Global data will be synced by event trigger.  

### `PlanetFactory`
- Load when client arrives on a new planet. 
- Unload when client leave the star system.  

### `DysonSphere` 
- Load when client arrives on a new star system, or change view star in `DysonEditor`.
- Unload when client leave the star system.  

## Mod data
The data of players is stored in `[saveName].server` in the same folder of game save.  
Client's key location is `[userName]\Documents\Dyson Sphere Program\player.key`