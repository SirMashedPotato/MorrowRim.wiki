_MorrowRim_Orsimir.CompProperties_BeserkerRage_ causes a pawn to gain the specified hediff once their pain level rises above 60%. This was originally made for Orsimer, but is also included in MorrowRim. Of course this comp can be used for non-rage based purposes.

**A simpler example, from the ogrim**
```xml
<comps>
     <li Class="MorrowRim_Orsimir.CompProperties_BeserkerRage">
          <hediffDef>MorrowRim_TitanMode</hediffDef>
          <enableAugments>false</enableAugments>
          <enableTracker>false</enableTracker>
     </li>
</comps>
```
Any ogrim will gain the `MorrowRim_TitanMode` hediff once it reaches 60% pain. Augments and trackers are disabled, as they are not needed for the ogrim.

**A more complicated example, from Orsimer**
```xml
<comps>
     <li Class="MorrowRim_Orsimir.CompProperties_BeserkerRage">
          <hediffDef>MorrowRim_BeserkerRage</hediffDef>
          <recordDef>MorrowRim_OrsimerEnrages</recordDef>
          <enableAugments>true</enableAugments>
          <totems>
               <li>MorrowRim_Apparel_TotemWroth</li>
               <li>MorrowRim_Apparel_TotemFury</li>
               <li>MorrowRim_Apparel_TotemFuror</li>
               <li>MorrowRim_Apparel_TotemArchotech</li>
          </totems>
          <augments>
               <li>MorrowRim_BeserkerWroth</li>
               <li>MorrowRim_BeserkerFury</li>
               <li>MorrowRim_BeserkerFuror</li>
               <li>MorrowRim_ArchotechsRage</li>
          </augments>
     </li>
</comps>
</comps>
```

**recordDef**

By default `enableTracker` is set to `true`, so unless you set it to `false` you will need to add a `recordDef`. This record is incremented by one whenever a pawns beserker rage is activated.

**totems** & **augments**

These are two lists, `totems` a list of `ThingDef`, and `augments` a list of `HediffDef`. If `enableAugments` is set to `true`, then you will want to add to these lists.

Assuming `enableAugments` is set to `true`, the beserker comp will check if the pawn is wearing any apparel from the `totems` list. If they are, then the corresponding hediff from `augments` will be activated instead of `hediffDef`. As these lists are linked, the index of the totem should match the index of the hediff.

If the pawn isn't wearing any of the listed apparel, the comp will default to `hediffDef`. If the pawn has any of the listed hediff defs from `augments`, or the hediff def from `hediffDef`, they will not be able to gain **any** rage hediff from their comp.

**Rage Hediffs**

You will want to set up the rage hediffs a specific way, to prevent a pawn being able to enter an essentially permanent rage. All the rage hediffs in MorrowRim and Orsimer have two stages. The first is a drained stage, which weakens the pawn, and the second is the enraged state, which empowers them. The second stage should have `minSeverity` set above `0.0`, the specific value will depend on how long you want the 'cooldown' to last.

**Patching in new augments**

Very simple, you will need an apparel def and a hediff def, which can be included in the same patch if needed. Then you can just modify the below patch.

```xml
<li Class="PatchOperationAdd">
     <xpath>/Defs/AlienRace.ThingDef_AlienRace[defName = "MorrowRim_OrsimerRace"]/comps/li[@Class="MorrowRim_Orsimir.CompProperties_BeserkerRage"]/totems</xpath>
     <value>
          <li>MorrowRim_Apparel_TotemTitan</li>
     </value>
</li>
				
<li Class="PatchOperationAdd">
     <xpath>/Defs/AlienRace.ThingDef_AlienRace[defName = "MorrowRim_OrsimerRace"]/comps/li[@Class="MorrowRim_Orsimir.CompProperties_BeserkerRage"]/augments</xpath>
     <value>
          <li>MorrowRim_TitanMode</li>
     </value>
</li>
```

For an alien race, such as Orsimer, you may also want to restrict the apparel to them.

```xml
<li Class="PatchOperationAdd">
     <xpath>/Defs/AlienRace.ThingDef_AlienRace[defName = "MorrowRim_OrsimerRace"]/alienRace/raceRestriction/apparelList</xpath>
     <value>
          <li>MorrowRim_Apparel_TotemTitan</li>
     </value>
</li>
```