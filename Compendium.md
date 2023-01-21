The compendium is a library of resources that Quest Lord can refer to when adding content into the game. The compendium includes but is not limited to: character classes, items, monsters, status effects, etc. Each type of compendium resource and sub-resource has a specific set of fields detailed below.

To start, all compendium resources have at least an `id` field and a `name` field.

## Item

Generic items only have three required fields, though different item types require different additional fields.

```
{
  id: string,
  name: string,
  type: string
}
```
**type:** the type of item. e.g. weapon, armor, consumable, etc.

### Weapon

```
Item {
  damage: string,
  properties: string[]
}
```

### Armor

```
Item {
  ac: string,
  category: string
}
```