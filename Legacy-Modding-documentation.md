# Creating custom Advancements (added v0.2.0-DEV-SNAPSHOT+20250117)
## v0.2.0-DEV-SNAPSHOT+20250117 - latest
```javascript
new Advancement(name,condition)
```
```javascript
new Advancement("My New Advancement","game.stats.lifetimewheat > 1000")
```

# [DEPRECATED] Creating custom Crops using `Croptype` (added v0.2.0-DEV-SNAPSHOT+20250125)
> ⚠️ `Croptype` has been **deprecated** as of v0.2.0-rc.2 and will be removed in a future release.
> Use `CropType` instead.
## v0.2.0-DEV-SNAPSHOT+20250227 - latest
```javascript
new Croptype(name, svgIconForCrop, svgIconForInfectedCrop, svgIconForGrowingCrop, svgIconForInfectedGrowingCrop, cropBuy, cropSell, seedBuy, seedSell)
```
```javascript
new Croptype("Carrot", "<svg></svg>", "<svg></svg>", "<svg></svg>", "<svg></svg>", 1, 0.5, 0.2, 0.05)
```
## v0.2.0-DEV-SNAPSHOT+20250129 - v0.2.0-DEV-SNAPSHOT+20250224
```javascript
new Croptype(name, svg_icon_for_crop, svg_icon_for_infected_crop, svg_icon_for_growing_crop, svg_icon_for_infected_growing_crop, cropbuy, cropsell, seedbuy, seedsell)
```
```javascript
new Croptype("Carrot", "<svg></svg>", "<svg></svg>", "<svg></svg>", "<svg></svg>", 1, 0.5, 0.2, 0.05)
```
## v0.2.0-DEV-SNAPSHOT+20250126
```javascript
new Croptype(name, svg_icon_for_crop, svg_icon_for_infected_crop, svg_icon_for_growing_crop, cropbuy, cropsell, seedbuy, seedsell)
```
```javascript
new Croptype("Carrot", "<svg></svg>", "<svg></svg>", "<svg></svg>", 1, 0.5, 0.2, 0.05)
```
## v0.2.0-DEV-SNAPSHOT+20250125
```javascript
new Croptype(name, svg_icon_for_crop, svg_icon_for_infected_crop, cropbuy, cropsell, seedbuy, seedsell)
```
```javascript
new Croptype("Carrot", "<svg></svg>", "<svg></svg>", 1, 0.5, 0.2, 0.05)
```

# Creating custom Stats (added v0.2.0-rc.1)
## v0.2.0-rc.1 - latest
```javascript
new Stat(id, displayName)
```
```javascript
new Stat("TimeSpent", "Time Spent Playing")
```

# Creating custom Crops using `CropType` (added v0.2.0-rc.2)
## v0.2.0-rc.2 - latest
```javascript
new CropType(name, svgIconForCrop, svgIconForInfectedCrop, svgIconForGrowingCrop, svgIconForInfectedGrowingCrop, cropBuy, cropSell, seedBuy, seedSell)
```
```javascript
new CropType("Carrot", "<svg></svg>", "<svg></svg>", "<svg></svg>", "<svg></svg>", 1, 0.5, 0.2, 0.05)
```