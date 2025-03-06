#Mobs
From [MythicMobs]<br>

## Custom Mobs
_MythicMobs>Mobs>MazeRunnerInner_

## Maze Spawners
_MythicMobs>Spawners_<br>
Spawners around the maze that spawn custom mobs over an interval<br>
`/mm s create <name> 50%RunnerInner,50%TankInner`<br>
Naming Convention: mob_room_<#><i/m/o>_<secondary_spawners>
**Only Update Spawner YML File While Server is Off**

## Example Mobs
https://github.com/SXRWahrheit/MythicMobs-Files


## Random Mob Spawn
Mobs that spawn at night inside the maze <br>
`\plugins\MythicMobs\RandomSpawns\MazeNightMobRandomSpawn.yml`<br>
Tick Conditions: <br>
`Conditions:
    - worldtime{t=13000to23000} true`

## AJLeaderboards
added Leaderboards stats for players to have a endgame long term goal
The main one being Tracking mob Kills through Mythic Mobs %mythic_var_<BossName>Kill% which has tracking mythic skills behind it in the mob and skill config locations.


## Adding a New Model
Add the Mythic Mob & Skills
Add the Blueprint to Model Engines blueprint folder
Update the resource pack and upload it
/meg reload
grab new resource pack and upload it

## Custom Damages and Defenses
To setup Custom Damages you must first create a Fabled Skill to attach to the Mob <br>
Add the Skill to your Mythic Mob: <br>
```
Dummy:
  Type: ZOMBIE
  Display: 'Dummy'
  Health: 400000000
  Damage: 5
  Equipment:
    - leather_chestplate{color=BROWN} CHEST
    - leather_leggings{color=BROWN} LEGS
    - leather_boots{color=BROWN} FEET
  Disguise: armorstand
  Skills:
  - skill{s=BasicMeleeAttack} @Target ~onAttack 0.5
```
`
BasicMeleeAttack:
  Skills:
  - cancelevent
  - command{c="class mobcast <mob.uuid> basis_melee_attack"} @Target
`
To add Defenses attach a piece of Equipment that is generated through /genitem
Use Mythic Mob /mm createitem ?? 
Attch the Item through Mythic Mob Equipment