The compendium is a library of resources that the controller can refer to when adding content into the game. The compendium includes but is not limited to: character classes, items, monsters, status effects, etc. Each type of compendium resource and sub-resource has a specific set of fields detailed below.

To start, all compendium resources have at least an `id` field and a `name` field.

## Item

Generic items only have four required fields, though different item types require different additional fields.
```
{
  id: string,
  name: string,
  type: string,
  value: number
}
```
_Fields:_
* **type:** the type of item, e.g. weapon, armor, consumable, etc.
* **value** the value in GP of the item

### Weapon

```
Item {
  damage: number,
  properties: string[]
}
```
_Fields:_
* **damage:** the damage bonus of the weapon
* **properties:** the properties of this weapon that determine usage, e.g. ranged, magic, two-handed

### Offhand

```
Item {
  effects: { [string]: number | string },
  properties: string[]
}
```
_Fields:_
* **effects:** effect values that can be applied to the wielder, e.g. a shield might have an effects value of { ac: 2 }
* **properties:** the properties of the offhand item that determine usage, e.g. heavy, magic

### Armor

```
Item {
  ac: number,
  category: string
}
```
_Fields:_
* **ac:** the defense value of the armor
* **category:** the category of armor, e.g. light, medium, heavy

### Consumable

```
Item {
  effects: { [string]: number | string }
}
```
_Fields:_
* **effects:** effect values that can be applied to a target creature, e.g. a potion might have an effects value of { hp: 2 }

## Class

```
{
  id: string,
  name: string,
  baseHp: number,
  baseDamage: number,
  startingWeapons: string[],
  startingArmor: string[],
  startingSpells: string[],
  startingItems: string[],
  lvlGains: { [string]: number | string | string[] }[]
}
```
_Fields:_
* **baseHp:** the base HP of the class
* **baseDamage:** the base damage of the class
* **startingWeapons:** the starting weapon and/or offhand wielded by the class
* **startingArmor:** the starting armor worn by the class
* **startingSpells:** the starting spells known by the class
* **startingItems:** the starting inventory of the class
* **lvlGains:** the effects and bonuses applied to characters of this class for each level

## Creature

### Monster

```
{
  id: string,
  name: string,
  lvl: number,
  hp: number,
  damage: number,
  weapons: string[],
  armor: string[],
  loot: string[],
  zones: string[]
}
```
_Fields:_
* **lvl:** the level of the monster, used for balancing encounters
* **hp:** the HP of the monster before bonuses
* **damage:** the damage of the monster before bonuses
* **weapons:** the weapons wielded by the monster
* **armor:** the armor worn by the monster
* **loot:** the items dropped by the monster on death
* **zones:** the biomes that this monster can spawn in