# LiveAPIEvents

Everything that occurs ingame is broadcasted to the websocket, this page shows what each event contains and some helpful notes

***
## player Data

All player data follows the same structure (as shown below) these docs often refer to 'player'.

Most events include player, though sometimes it is named differently

### Rundown
player is a dict that contains alot of data on a specific player

`name` _(str)_: The username of the player\
`teamID` _(int)_: The teamID of the player. _**0** is world, **1** is observer, **2** is for team 1, **3** is for team 2 and so on_\
`pos` _(dict)_: Dict contains the x, y & z coordinates of the player\
|_ `x` _(float)_: player x coordinate\
|_ `y` _(float)_: player y coordinate\
|_ `z` _(float)_: player z coordinate\
`angles` _(dict)_: Dict contains the x, y & z camera angle of the player\
|_ `x` _(float)_: player x angle\
|_ `y` _(float)_: player y angle\
|_ `z` _(float)_: player z angle\
`nucleusHash` _(str)_: The hash of the player. _Hash will always be the same for a particular player (Changing username will not change the hash)_\
`hardwareName` _(str)_: The platform/hardware of the player\
`teamName` _(str)_: The teamname of the player\
`squadIndex` _(int)_: The position of the player within the team\
`character` _(str)_: The character/legend the player is\
`skin` _(str)_: The name of the currently equipped legend skin

### Example
 
```json
{
"player": {
  "name": "CatotronExists",
  "teamId": 2,
  "pos": {
    "x": -114.625,
    "y": -205,
    "z": 809.375
  },
  "angles": {
    "x": -10.0390625,
    "y": -16.3037109375,
    "z": 1.23046875
  },
  "nucleusHash": "ad431d95fd8cdaf5e56f2b661cada2fb",
  "hardwareName": "PC_STEAM",
  "teamName": "Team 1",
  "squadIndex": 1,
  "character": "Pathfinder",
  "skin": "Orginal"
  }
}
  ```
> [!NOTE]
> hardwareName can be one of the following

| Raw | Common
|---|---|
| PC | PC (EA App)
| PC_STEAM | PC (Steam)
| PS4 | PlayStation 4
| PS5 | PlayStation 5
| !!!MORE | !!!MORE

## init
Fires upon a connection between websocket and game client !!!and or when a game begins

### Example
```json
{
"timestamp": "1735689600",
"category": "init",
"gameVersion": "Build ID: R5pc_r5-201_J39_CL6494962_EX6496286_2024_04_05_17_54",
"platform": "",
"name": ""
}
```
> [!NOTE]
> Both "platform" and "name" are both completely unused

> [!TIP]
> The "init" LiveAPIEvent can be used to check if the websocket and game client have successfully connected

## gameStateChanged
Fires whenever the game state changes

### Example
```json
{
"timestamp": "1735689600"
"category": "gameStateChanged"
}
```

### Example
```json
{
"timestamp": "1735689600"
"category": ""
}
```
