### PlantProperties, I don't have a subtitle
The _PlantProperties_ mod extension should only be added to plants, as it will not do anything for something that is not a plant. This mod extension is used by several Harmony patches in MorrowRim, adding a growth rate boost during an ash storm, or forcing the plant onto certain terrain.

**An example taken from the trama shrub**
```xml
<modExtensions>
     <li Class="MorrowRim.PlantProperties">
          <forceOntoTerrain>true</forceOntoTerrain>
          <ashLover>true</ashLover>
          <whitelist>false</whitelist>
          <terrainList>
               <li>Marsh</li>
               <li>MarshyTerrain</li>
               <li>MorrowRim_SoftAsh</li>
          </terrainList>
     </li>
</modExtensions>
```
**forceOntoTerrain**

This can be used to force this plant onto specified terrain defs when spawned as a wild plant, and is used by the `WildPlantSpawner_CalculatePlantsWhichCanGrowAt_Patch` Harmony patch. It's a bool, and thus can either be set to `true` or  `false`.

**whitelist**

This is used in conjunction with `forceOntoTerrain`, and simply inverts the terrain checks. If set to `true`, the plant will only be able to spawn on the specified terrain.

**terrainList**

This is a list of `TerrainDef`s, and is used in conjunction with `forceOntoTerrain` and `whitelist`. If `forceOntoTerrain` is set to true, then the plant will **never** spawn on the listed terrain defs. If `whitelist` is also set to true, the plant will **only** be able to spawn on the listed terrain defs.

In the above example, wild trama shrub will never spawn on marsh, marshy soil or ash-enriched soil.

As an additional note, the Harmony patch is not capable of forcing plants to spawn on terrain they would never be able to spawn on. So the addition of `Marsh` is somewhat redundant by default.

**ashLover**

This is used by the `Plant_GrowthRate_AshStormPatch` Harmony patch. This causes plants to gain a boost to growth rate during weather that is marked as an ash storm, which will be covered by the `WeatherProperties` page. The plant will need to be unroofed to receive this boost.

**ashLoverDegree**

``public float ashLoverDegree = 0.1f;``

This is the percentage boost to growth rate the plant will receive. By default, any plant that is an `ashLover` will gain a 10% boost to growth rate.
