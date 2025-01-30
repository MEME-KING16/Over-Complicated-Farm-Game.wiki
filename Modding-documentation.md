# Creating custom Advancements (v0.2.0-DEV-SNAPSHOT+20250117 - latest)[[Legacy](https://github.com/MEME-KING16/Over-Complicated-Farm-Game/wiki/Legacy-Modding-documentation#creating-custom-advancements-added-v020-dev-snapshot20250117)]
```javascript
new Advancement(name,condition)
```
```javascript
new Advancement("My New Advancement","game.stats.lifetimewheat > 1000")
```

# Creating custom Crops(v0.2.0-DEV-SNAPSHOT+20250129 - latest)[[Legacy](https://github.com/MEME-KING16/Over-Complicated-Farm-Game/wiki/Legacy-Modding-documentation#creating-custom-cropsadded-v020-dev-snapshot20250125)]
```javascript
new Croptype(name, svg_icon_for_crop, svg_icon_for_infected_crop, svg_icon_for_growing_crop, svg_icon_for_infected_growing_crop, cropbuy, cropsell, seedbuy, seedsell)
```
```javascript
new Croptype("Carrot", "<svg></svg>", "<svg></svg>", "<svg></svg>", "<svg></svg>", 1, 0.5, 0.2, 0.05)
```