# Saddle

`Saddle` can be added to creatures that do not have one already using a custom MonsterDB.Saddle script. Simply add the field `Saddle` to any creature and modify the fields.

```yml
hoverText: string
maxUseRange: float
detachOffset: Vector3
attachAnimation: string
maxStamina: float
runStaminaDrain: float
swimStaminaDrain: float
staminaRegen: float
staminaRegenHungry: float
drownEffects: EffectList
mountIcon: string             # Sprite ID
# MonsterDB fields
attachOffset: Vector3
attachParent: string
```

See file `Resources.Sprites.Names.txt` for available sprite IDs

## How to add Saddle

MonsterDB allows to make any creature rideable. If you add the field `Saddle` to a creature file, it will check if the creature has the component. If it does not, then it will add MonsterDB unique variant of a `Saddle` component that will handle the behaviour.

1. Add `Saddle` field and subfields to creature
2. Define fields
3. Load MonsterDB
4. While in-game, modify file to setup the attach position correctly

You can use the command: `monsterdb export_bones` to get a file with the bone structure of the creature to find the name of the specific joint you would like to attach to. (recommended to do so)

If `attachOffset` is defined, it will move the position of the attach transform, which is what the player attaches to.

If `attachParent` is defined, the attach transform will be a child of the specific joint, if not, then it will attach to the root of the creature.

## Example: Rideable Deer

```yml
GameVersion: 0.221.4
ModVersion: 0.2.0
Type: Character
Prefab: Deer
AI:
  consumeItems:
  - Carrot
  - Turnip
  - Onion
  - Mushroom
  - Raspberry
  - Blueberries
  consumeRange: 1
  consumeSearchRange: 10
  consumeSearchInterval: 10
# If field removed, will remove component
Drops: {}
# If field removed, will remove component
Tameable:
  fedDuration: 600
  tamingTime: 1800
  startsTamed: false
  tamedEffect:
    effectPrefabs:
      - prefab: fx_creature_tamed
  sootheEffect:
    effectPrefabs:
      - prefab: vfx_creature_soothed
  petEffect:
    effectPrefabs:
      - prefab: fx_boar_pet
  commandable: false
  unsummonDistance: 0
  unsummonOnOwnerLogoutSeconds: 0
  levelUpOwnerSkill: None
  levelUpFactor: 1
  # saddleItem: Carrot
  dropSaddleOnDeath: true
  dropItemVel: 5
  tamingSpeedMultiplierRange: 60
  tamingBoostMultiplier: 2
  nameBeforeText: true
  tameText: $hud_tamelove
Saddle:
  maxUseRange: 6
  attachAnimation: attach_lox
  maxStamina: 240
  runStaminaDrain: 1
  swimStaminaDrain: 5
  staminaRegen: 0.2
  staminaRegenHungry: 0.1
  attachOffset:
    x: -0.5
    y: 0
    z: 0
  attachParent: Spine1
  mountIcon: TrophyDeer
```