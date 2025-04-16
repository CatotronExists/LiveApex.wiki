# LiveAPIEvents

Everything that occurs ingame is broadcasted to the websocket, this page shows what each event contains and some helpful notes.

***
## player Data

All player data follows the same structure (as shown below) these docs often refer to 'player'. Most events include player, though sometimes it is named differently

player is a dict that contains alot of data on a specific player

**Example**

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
  "currentHealth": 100,
  "maxHealth": 100,
  "shieldHealth": 50,
  "shieldMaxHealth": 50,
  "nucleusHash": "ad431d95fd8cdaf5e56f2b661cada2fb",
  "hardwareName": "SEE LIST",
  "teamName": "Team 1",
  "squadIndex": 1,
  "character": "Pathfinder",
  "skin": "Orginal"
  }
}
```

[hardwareName List](https://github.com/CatotronExists/LiveApex/wiki/Lists#platforms)

> [!NOTE]
> **teamId** 0 is world, **teamId** 1 is observer, **teamId** 2 is team 1 and so on.

## init
Fires upon a connection between websocket and game client

**Example**
```json
{
"timestamp": "1742957000",
"category": "init",
"gameVersion": "Build ID: R5pc_r5-241_J17_CL8728955_2025_03_14_15_16",
"apiVersion": {
 "majorNum": 2,
 "minorNum": 3,
 "buildstamp": 962415,
 },
"platform": "SEE LIST"
}
```

[Platform List](https://github.com/CatotronExists/LiveApex/wiki/Lists#platforms)

> [!TIP]
> The **"init"** LiveAPIEvent can be used to check if the websocket and game client have successfully connected

> [!WARNING]
> If the game client is ever 'kicked for inactivity' init will no longer fire and a client restart is required

## matchSetup
Fired sometime between WaitingForPlayers - Prematch game states

**Example**
```json
{
"timestamp": "1742957000",
"category": "matchSetup",
"map": "SEE MAP LIST",
"playlistName": "SEE PLAYLIST NAME LIST",
"playlistDesc": "SEE PLAYLIST DESC LIST",
"datacenter": {
 "name": "SEE DATACENTER LIST"
 },
"aimAssistOn": true,
"serverID": "1:123456:12345:12345678",
"startingLoadout": {"SEE CURRENT STARTING LOADOUT"}
}
```

[Map List](https://github.com/CatotronExists/LiveApex/wiki/Lists#maps)\
[Playlist Names](https://github.com/CatotronExists/LiveApex/wiki/Lists#playlist-names)\
[Playlist Descriptions](https://github.com/CatotronExists/LiveApex/wiki/Lists#playlist-descriptions)\
[Datacenter List](https://github.com/CatotronExists/LiveApex/wiki/Lists#game-states)\
[Starting Loadout](https://github.com/CatotronExists/LiveApex/wiki/Lists#current-starting-loadout)

## gameStateChanged
Fires whenever the game state changes

**Example**
```json
{
"timestamp": "1742957000",
"category": "gameStateChanged",
"state": "SEE LIST"
}
```

[State List](https://github.com/CatotronExists/LiveApex/wiki/Lists#game-states)

> [!NOTE]
> **Playing** state may fire immediately after **Prematch**

## matchStateEnd
Fires when a match ends

**Example**
```json
{
"timestamp": "1742957000",
"category": "matchStateEnd",
"state": "WinnerDetermined",
"winner": [{"LIST OF PLAYER DICTS, ONE FOR EACH PLAYER IN THAT TEAM"}]
}
```

## characterSelected
Fires when a player selects a legend

**Example**
```json
{
"timestamp": "1742957000",
"category": "characterSelected",
"player": {"SEE PLAYER"}
}
```

> [!NOTE]
> At the start of a game all **angles** and **positions** will be identical for players, observers may have differing angles due to their camera not being locked

> [!WARNING]
> At the start of a game **currentHealth**, **maxHealth**, **shieldHealth**, **shieldMaxHealth** can be set to 0

## observerSwitched
Fires whenever an observer changes who they are watching

**Example**
```json
{
"timestamp": "1742957000",
"category": "observerSwitched",
"observer": {"SEE PLAYER (DATA ON OBSERVER)"},
"target": {"SEE PLAYER (NEWLY OBSERVED PLAYER)"},
"targetTeam": [{"LIST OF PLAYER DICTS, ONE FOR EACH PLAYER IN THAT TEAM"}]
}
```

> [!NOTE]
> A list entry in **targetTeam** will match the player in **target**

## inventoryPickUp
Fires when a player picks up an item

**Example**
```json
{
"timestamp": "1742957000",
"category": "inventoryPickUp",
"player": {"SEE PLAYER"},
"item": "SEE ITEM LIST",
"quantity": 1
}
```

[Item List](https://github.com/CatotronExists/LiveApex/wiki/Lists#all-items)

## weaponSwitched
Fires when a player changes weapon, switching weapons on the floor or in inventory.

**Example**
```json
{
"timestamp": "1742957000",
"category": "weaponSwitched",
"player": {"SEE PLAYER"},
"oldWeapon": "SEE WEAPON LIST",
"newWeapon": "SEE WEAPON LIST"
}
```

[Weapon List](https://github.com/CatotronExists/LiveApex/wiki/Lists#weapons)

> [!NOTE]
> Some legend abilities may show up as 'weapons'

## inventoryUse
Fires when an item is used from a player's inventory

**Example**
```json
{
"timestamp": "1742957000",
"category": "inventoryUse",
"player": {"SEE PLAYER"},
"item": "SEE ITEM LIST",
"quantity": 1
}
```

[Item List](https://github.com/CatotronExists/LiveApex/wiki/Lists#all-items)

## ammoUsed
Fires after a player stops using ammo

**Example**
```json
{
"timestamp": "1742957000",
"category": "ammoUsed",
"player": {"SEE PLAYER"},
"ammoType": "SEE AMMO LIST",
"ammoUsed": 1,
"oldAmmoCount": 200,
"newAmmoCount": 199
}
```

[Ammo List](https://github.com/CatotronExists/LiveApex/wiki/Lists#ammo-types)

## grenadeThrown
Fires when a grenade is thrown by a player

**Example**
```json
{
"timestamp": "1742957000",
"category": "grenadeThrown",
"player": {"SEE PLAYER"},
"linkedEntity": "SEE LIST"
}
```

[linkedEntity (Grenade) List](https://github.com/CatotronExists/LiveApex/wiki/Lists#grenade-types)

> [!NOTE]
> **linkedEntity** can include some tacticals and ultimate abilities

## inventoryDrop
Fires when a player drops an item

**Example**
```json
{
"timestamp": "1742957000",
"category": "inventoryDrop",
"player": {"SEE PLAYER"},
"item": "SEE ITEM LIST",
"quantity": 1,
"extraData": ["ANY EXTRA DATA, RARE FOR ANY DATA TO SHOW HERE"]
}
```

[Item List](https://github.com/CatotronExists/LiveApex/wiki/Lists#all-items)

## blackMarketAction
Fires when a player loots from a black market

**Example**
```json
{
"timestamp": "1742957000",
"category": "blackMarketAction",
"player": {"SEE PLAYER"},
"item": "SEE ITEM LIST"
}
```

[Item List](https://github.com/CatotronExists/LiveApex/wiki/Lists#all-items)

> [!NOTE]
> This event doesnt say how many of each item is taken, **inventoryPickUp** will fire at the same time with the item and quantity.

## playerUltimateCharged
Fires when a player's ultimate ability is charged

***Example**
```json
{
"timestamp": "1742957000",
"category": "playerUltimateCharged",
"player": {"SEE PLAYER"},
"linkedEntity": "SEE LIST",
}
```

[linkedEntity (Ultimate) List](https://github.com/CatotronExists/LiveApex/wiki/Lists#abilities)

## playerAbilityUsed
Fires when a player uses an ability

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerAbilityUsed",
"player": {"SEE PLAYER"},
"linkedEntity": "SEE LIST"
}
```

[linkedEntity (Ability) List](https://github.com/CatotronExists/LiveApex/wiki/Lists#abilities)

## playerUpgradeTierChanged
Fires when a player levels up their evo shield

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerUpgradeTierChanged",
"player": {"SEE PLAYER"},
"level": 2
}
```

## legendUpgradeSelected
Fires when a player selects a legend upgrade

**Example**
```json
{
"timestamp": "1742957000",
"category": "legendUpgradeSelected",
"player": {"SEE PLAYER"},
"upgradeName": "SEE UPGRADE LIST",
"upgradeDesc": "SEE UPGRADE LIST",
"level": 2
}
```

[Upgrades](https://github.com/CatotronExists/LiveApex/wiki/Lists#upgrade-list)

## playerDamaged
Fires when a player is damaged

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerDamaged",
"attacker": {"SEE PLAYER (ATTACKER)"},
"victim": {"SEE PLAYER (VICTIM)"},
"weapon": "SEE WEAPON LIST",
"damageInflicted": 10
}
```

[Weapon List](https://github.com/CatotronExists/LiveApex/wiki/Lists#weapons)

## playerStatChanged
Fires when a player's stats change

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerStatChanged",
"player": {"SEE PLAYER"},
"statName": "SEE LIST",
"newValue": 1
}
```

[Stat List](https://github.com/CatotronExists/LiveApex/wiki/Lists#game-states)

## playerDowned
Fires when a player is downed

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerDowned",
"player": {"SEE PLAYER (THE KILLER)"},
"victim": {"SEE PLAYER (THE VICTIM)"}
}
```

## playerKilled
Fires when a player is killed

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerKilled",
"player": {"SEE PLAYER (THE KILLER)"},
"victim": {"SEE PLAYER (THE VICTIM)"}
}
```

## playerAssist
Fires when a player assists in a kill

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerAssist",
"assistant": {"SEE PLAYER (ASSISTANT)"},
"victim": {"SEE PLAYER (VICTIM)"},
"weapon": "SEE WEAPON LIST"
}
```

[Weapon List](https://github.com/CatotronExists/LiveApex/wiki/Lists#weapons)

## playerRevive
Fires when a player is revived

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerRevive",
"player": {"SEE PLAYER"},
"revived": {"SEE PLAYER (RECENTLY REVIVED PLAYER)"}
}
```

## playerRespawnTeam
Fires when a player respawns team member(s)

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerRespawnTeam",
"player": {"SEE PLAYER (PLAYER WHO RESPAWNED TEAMMATE(S))"},
"respawned": "NAME(S) OF PLAYER(S) RESPAWNED SEPERATED BY ',' (E.G. 'Player1, Player2')",
"respawnedTeammates": [{"LIST OF PLAYER DICTS, ONE FOR EACH PLAYER THAT WAS RESPAWNED"}]
}
```

> [!WARNING]
> **respawned** is being deprecated 

## squadEliminated
Fires when a squad is eliminated

**Example**
```json
{
"timestamp": "1742957000",
"category": "squadEliminated",
"sqaud": [{"LIST OF PLAYER DICTS, ONE FOR EACH PLAYER IN THAT TEAM"}]
}
```

## bannerCollected
Fires when a player collects a banner

**Example**
```json
{
"timestamp": "1742957000",
"category": "bannerCollected",
"player": {"SEE PLAYER"},
"collected": {"SEE PLAYER (PLAYER WHOSE BANNER WAS COLLECTED)"}
}
```

## playerConnected
Fires whenever a player connects to the game, LiveAPI is spammed with these events at the start of a game

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerConnected",
"player": {"SEE PLAYER"}
}
```

> [!NOTE]
> At the start of a game all **angles** and **positions** will be identical for players, observers may have differing angles due to their camera not being locked

> [!NOTE]
> **character** is set to a random legend and **skin** is set to Orginal

> [!WARNING]
> At the start of a game **currentHealth**, **maxHealth**, **shieldHealth**, **shieldMaxHealth** can be set to 0

## playerDisconnected
Fires when a player is disconnected from the server

**Example**
```json
{
"timestamp": "1742957000",
"category": "playerDisconnected",
"player": {"SEE PLAYER"},
"canReconnect": true,
"isAlive": true
}
```

## ringStartClosing
Fires when the ring starts closing

**Example**
```json
{
"timestamp": "1742957000",
"category": "ringStartClosing",
"stage": "0",
"center": {
 "x": 0.0,
 "y": 0.0,
 "z": 0.0
 },
"currentRadius": 0.0,
"endRadius": 0.0,
"shrinkDuration": 0.0
}
```

> [!NOTE]
> *stage* starts at index 0

## ringFinishedClosing
Fires when the ring has finished closing

**Example**
```json
{
"timestamp": "1742957000",
"category": "ringFinishedClosing",
"stage": "0",
"center": {
 "x": 0.0,
 "y": 0.0,
 "z": 0.0
 },
"currentRadius": 0.0,
"shrinkDuration": 0.0
}
```

> [!NOTE]
> **stage** starts at index 0

## wraithPortal
Fires when a player has used a Wraith Portal

**Example**
```json
{
"timestamp": "1742957000",
"category": "wraithPortal",
"player": {"SEE PLAYER"}
}
```

## revenantForgedShadowDamaged
Fires when Revenant's ult takes damage

**Example**
```json
{
"timestamp": "1742957000",
"category": "revenantForgedShadowDamaged",
"attacker": {"SEE PLAYER (PLAYER DAMAGING REVENANT"},
"victim": {"SEE PLAYER (THE REVENANT"},
"damageInflicted": 10
}
```

## gibraltarShieldAbsorbed
Fires when a Gibraltar's arm shield absorbs damage

**Example**
```json
{
"timestamp": "1742957000",
"category": "gibraltarShieldAbsorbed",
"attacker": {"SEE PLAYER (ATTACKER)"},
"victim": {"SEE PLAYER (GIBRALTAR)"},
"damageInflicted": 10
}
```

## ziplineUsed
Fires when a player uses a zipline

**Example**
```json
{
"timestamp": "1742957000",
"category": "ziplineUsed",
"player": {"SEE PLAYER"},
"linkedEntity": "zipline"
}
```

> [!NOTE]
> **linkedEntity** is always 'zipline'

## warpGateUsed
Fires when a player uses a warpgate

**Example**
```json
{
"timestamp": "1742957000",
"category": "warpGateUsed",
"player": {"SEE PLAYER"},
}
```

## arenasItemSelected
Fires when a player selects an item in arenas

**Example**
```json
{
"timestamp": "1742957000",
"category": "arenasItemSelected",
"player": {"SEE PLAYER"},
"item": "",
"quantity": 1,
}
```

> [!WARNING]
> This event is unused since the removal of arenas on 15/02/2023

## arenasItemDeselected
Fires when a player deselects an item in arenas

***Example**
```json
{
"timestamp": "1742957000",
"category": "arenasItemDeselected",
"player": {"SEE PLAYER"},
"item": "",
"quantity": 1,
}
```

> [!WARNING]
> This event is unused since the removal of arenas on 15/02/2023