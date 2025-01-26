# Creating custom Advancements (as of v0.2.0-DEV-SNAPSHOT+20250117)
```javascript
new Advancement("My New Advancement","game.stats.lifetimewheat > 1000")
```

# Creating custom Crops(as of v0.2.0-DEV-SNAPSHOT+20250125)
```javascript
new Croptype(name, svg_icon, svg_icon_for_infected_crop, cropbuy, cropsell, seedbuy, seedsell)
```
```javascript
new Croptype("Carrot", "<svg></svg>", "<svg></svg>", 1, 0.5, 0.2, 0.05)
```