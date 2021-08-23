### ExtendedRaceProperties, or How to Survive Ash Storms
The _ExtendedRaceProperties_ mod extension, contrary to it's name, can be added to a number of defs to modify how they are treated by ash storms. The possible uses depend on what it is added to. For instance a pawn can be made immune or mechanical to ash storms, while a hediff or trait can only make a pawn immune.

**For pawns (placed in the thing def)**
```xml
<modExtensions>
     <li Class="MorrowRim.ExtendedRaceProperties">
          <ashResistant>Resistant</ashResistant>
     </li>
</modExtensions>
```
This means that any pawn of that def will no longer receive ash build-up during an ash storm.
Alternatively `ashResistant` can be set to `Susceptible` or `Mechanical`. `Susceptible` should almost never be set, as that is the default. `Mechanical` will prevent ash build-up and blindness during storms, but the pawn will instead periodically have servos clogged, reducing the efficiency of random body parts.

There are however reasons you may want to set a pawn to `Susceptible`. MorrowRim will automatically treat anything with Mechanoid flesh as `Mechanical`, and anything without a breathing pathway or breathing source, or anything with insectoid flesh, as `Resistant`. Setting a pawn to `Susceptible` will avoid these automatic patches.

It can be added to apparel, though only `Resistant` is checked. Headgear that covers the `FullHead` body part group def is automatically treated as being resistant. Adding `Susceptible` to apparel will bypass the automatic patch, and won't protect a pawn that is wearing it.

This mod extension can also be added to plants, traits and hediffs, though only `Resistant` will do anything. Plants with the mod extension will avoid damage during an ash storm, and pawns with a resistant trait or hediff will avoid ash build up.

**Put simply:**
* `Resistant` - protects from ash build-up for pawns, and damage for plants.
* `Mechanical` - protects from ash build-up for pawns, but they will instead suffer ash-clogged servos.
* `Susceptible` - Bypasses any auto patches, otherwise doesn't need to be set.

**Finally, an example of an xml patch adding ash resistance to the aerofleet from Alpha Animals:**
```xml
<li Class="PatchOperationAddModExtension">
<xpath>/Defs/ThingDef[defName="AA_Aerofleet"]</xpath>
     <value>
          <li Class="MorrowRim.ExtendedRaceProperties">
               <ashResistant>Resistant</ashResistant>
          </li>
     </value>
</li>	
```
***

### Plant Properties

***

### Weather Properties

***

### Yurt Extension

***
