If you are creating mods and want to interact with Energized Power, this page is for you!

Currently only recipes and the energized power book can be configured, in future releases all energy transfer rates, capacity values, consumption and production rates/factors can be configured.

# Recipes
Recipes can be added via configuration files like any other recipe.

## Charger
Example for charging Copper Ingots to get Energized Copper Ingots:
```json
{
  "type": "energizedpower:charger",
  "ingredient": {
    "item": "minecraft:copper_ingot"
  },
  "energy": 524288,
  "output": {
    "item": "energizedpower:energized_copper_ingot"
  }
}
```
Explanation:
- `type`: Must be set to `energizedpower:charger`
- `ingredient`: Must contain a single ingredient object (a single item/tag or a list of items/tags)
- `energy`: The amount of energy in FE which is required to charge the ingredient
- `output`: The output item stack (Count must be 1)

## Energizer
Example for energizing Copper Ingots to get Energized Copper Ingots:
```json
{
  "type": "energizedpower:energizer",
  "ingredient": {
    "item": "minecraft:copper_ingot"
  },
  "energy": 8192,
  "output": {
    "item": "energizedpower:energized_copper_ingot"
  }
}
```
Explanation:
- `type`: Must be set to `energizedpower:energizer`
- `ingredient`: Must contain a single ingredient object (a single item/tag or a list of items/tags)
- `energy`: The amount of energy in FE which is required to charge the ingredient
- `output`: The output item stack (Min count: 1, max count: 64)

## Crusher
Example for crushing Cobbelstone blocks to get Gravel:
```json
{
  "type": "energizedpower:crusher",
  "ingredient": {
    "tag": "forge:cobblestone/normal"
  },
  "output": {
    "item": "minecraft:gravel"
  }
}
```

Explanation:
- `type`: Must be set to `energizedpower:crusher`
- `ingredient`: Must contain a single ingredient object (a single item/tag or a list of items/tags)
- `output`: The output item stack (Min count: 1, max count: 64)

## Sawmill
Example for sawing Oak Logs to get Oak Planks:
```json
{
  "type": "energizedpower:sawmill",
  "ingredient": {
    "tag": "minecraft:oak_logs"
  },
  "output": {
    "item": "minecraft:oak_planks",
    "count": 4
  },
  "sawdustAmount": 2
}
```
- `type`: Must be set to `energizedpower:sawmill`
- `ingredient`: Must contain a single ingredient object (a single item/tag or a list of items/tags)
- `output`: The output item stack (Min count: 1, max count: 64)
- `sawdustAmount`: The amount of sawdust produced by the recipe (Will be put in the sawdust output slot) (Min count: 0, max count: 64) (If the count is set to 0, the sawdust output slot won't be used by the recipe)

### Sawmill with other secondary output item [v1.4.4 and newer]
Example for sawing Jukebox to get Oak Planks:
```json
{
  "type": "energizedpower:sawmill",
  "ingredient": {
    "item": "minecraft:jukebox"
  },
  "output": {
    "item": "minecraft:oak_planks",
    "count": 8
  },
  "secondaryOutput": {
    "item": "minecraft:diamond",
    "count": 1
  }
}
```
- `type`: Must be set to `energizedpower:sawmill`
- `ingredient`: Must contain a single ingredient object (a single item/tag or a list of items/tags)
- `output`: The output item stack (Min count: 1, max count: 64)
- `secondaryOutput`: The secondary output item stack (Min count: 0, max count: 64), If the count is set to 0, no secondary output will be produced.

## Compressor [v1.5.0 and newer]
Example for compressing Copper Ingots to get Copper Plates:
```json
{
  "type": "energizedpower:compressor",
  "ingredient": {
    "tag": "forge:ingots/copper"
  },
  "output": {
    "item": "energizedpower:copper_plate"
  }
}
```

Explanation:
- `type`: Must be set to `energizedpower:compressor`
- `ingredient`: Must contain a single ingredient object (a single item/tag or a list of items/tags)
- `output`: The output item stack (Min count: 1, max count: 64)

# Energized Power Book
[WIP]