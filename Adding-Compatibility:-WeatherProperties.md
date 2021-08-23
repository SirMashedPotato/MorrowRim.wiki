### WeatherProperties, I still don't have a subtitle
The _WeatherProperties_ mod extension can be added to both biomes and weather defs, though there are more features available for weather. This mod extension is used by the _GenCelestial_CelestialSunGlow_Patch_ Harmony patch, as well as several other functions in MorrowRim.

**For Biomes:**
```xml
<modExtensions>
<li Class="MorrowRim.WeatherProperties">
          <reduceLightLevels>true</reduceLightLevels>
          <reduceLightLevelsFactor>0.5</reduceLightLevelsFactor>
     </li>
</modExtensions>
```
The only variable two variables that are used for biomes are _reduceLightLevels_ and _reduceLightLevelsFactor_.

**reduceLightLevels**
A Boolean variable that controls whether a biome, or weather, reduces the light levels of the map. This is used by the _GenCelestial_CelestialSunGlow_Patch_ Harmony patch, and functions slightly differently for weathers and biomes.

If added to a biome, the lighting level will be reduced by _reduceLightLevelsFactor_ if the weather is anything but __Clear__.
If added to a weather, the lighting level will be reduced by _reduceLightLevelsFactor_ as soon as the weather begins.
Note that biomes take precedence. As an example, the lighting level of the __blighted ashlands__ is always reduced by 50%, regardless of any weather that may lower it by a lesser amount.

**forceOntoTerrain**