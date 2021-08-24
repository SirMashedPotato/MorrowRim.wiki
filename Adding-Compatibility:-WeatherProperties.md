### WeatherProperties, I still don't have a subtitle
The _WeatherProperties_ mod extension can be added to both biomes and weather defs, though there are more features available for weather. This mod extension is used by the `GenCelestial_CelestialSunGlow_Patch` Harmony patch, as well as several other functions in MorrowRim.

**For Biomes:**
```xml
<modExtensions>
<li Class="MorrowRim.WeatherProperties">
          <reduceLightLevels>true</reduceLightLevels>
          <reduceLightLevelsFactor>0.5</reduceLightLevelsFactor>
     </li>
</modExtensions>
```
The only two variables that are used for biomes are `reduceLightLevels` and `reduceLightLevelsFactor`.

**reduceLightLevels**

A Boolean variable that controls if a biome, or weather, reduces the light levels of the map. This is used by the `GenCelestial_CelestialSunGlow_Patch` Harmony patch, and functions slightly differently for weathers and biomes.

If added to a biome, the lighting level will be reduced by `reduceLightLevelsFactor` if the weather is anything but __Clear__.
If added to a weather, the lighting level will be reduced by `reduceLightLevelsFactor` as soon as the weather begins.
Note that biomes take precedence. As an example, the lighting level of the blighted ashlands is always reduced by 50%, regardless of any weather that may lower it by a lesser amount.

**For Weathers**
```
<modExtensions>
     <li Class="MorrowRim.WeatherProperties">
          <reduceLightLevels>true</reduceLightLevels>
          <reduceLightLevelsFactor>0.5</reduceLightLevelsFactor>
          <isAshStorm>true</isAshStorm>
     </li>
</modExtensions>
```

**increaseHeatLevels**

This, and it's related float, don't do anything yet.

**isAshStorm**

Simply denotes if a weather is an ash storm. Used by several functions in MorrowRim, so if a weather is an ash storm it should have this set to true.

**isBlightStorm**

Same as above, but for blight storms. Used for literally nothing yet.

**isFireStorm**

Same as above, but for volcanic weather. No real use.

**burnDamage**

The severity of the burns inflicted by the `MorrowRim.WeatherEvent_FireDamage` event maker.

**setFireToPawns** && **setFireToPlants**

Denotes if a weather can set fire to pawns or plants. Only used if the weather also has the `MorrowRim.WeatherEvent_FireDamage` event maker.

**fireSize**

The size of the fires set by the `MorrowRim.WeatherEvent_FireDamage` event maker.