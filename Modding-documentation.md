# Creating custom Advancements (v0.2.0-DEV-SNAPSHOT+20250117 - latest)[[Legacy](https://github.com/MEME-KING16/Over-Complicated-Farm-Game/wiki/Legacy-Modding-documentation#creating-custom-advancements-added-v020-dev-snapshot20250117)]
```javascript
new Advancement(name,condition)
```
```javascript
new Advancement("My New Advancement","game.stats.lifetimewheat > 1000")
```

# Creating custom Crops(v0.2.0-DEV-SNAPSHOT+20250227 - latest)[[Legacy](https://github.com/MEME-KING16/Over-Complicated-Farm-Game/wiki/Legacy-Modding-documentation#creating-custom-cropsadded-v020-dev-snapshot20250125)]
```javascript
new Croptype(name, svgIconForCrop, svgIconForInfectedCrop, svgIconForGrowingCrop, svgIconForInfectedGrowingCrop, cropBuy, cropSell, seedBuy, seedSell)
```
```javascript
new Croptype("Carrot", "<svg></svg>", "<svg></svg>", "<svg></svg>", "<svg></svg>", 1, 0.5, 0.2, 0.05)
```

# Creating custom Stats(v0.2.0-rc.1 - latest)[[Legacy](https://github.com/MEME-KING16/Over-Complicated-Farm-Game/wiki/Legacy-Modding-documentation#creating-custom-stats-added-v020-rc1)]
```javascript
new Stat(id, displayName)
```
```javascript
new Croptype("TimeSpent", "Time Spent Playing")
```