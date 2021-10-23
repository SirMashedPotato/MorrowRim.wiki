_StrangeButcher_ is a boolean variable included in the `MorrowRim.ExtendedRaceProperties` defModExtension. It is used to scale `butcherProducts` based on a pawns life stage, decreasing the actual yield for baby and juvenile life stages.

**An example, from the netch**
```xml
<modExtensions>
     <li Class="MorrowRim.ExtendedRaceProperties">
          <ashResistant>Resistant</ashResistant>
          <StrangeButcher>true</StrangeButcher>
     </li>
</modExtensions>
```
Using this, the actual yield of netch jelly when butchered will be divided 3 for the first life stage, and divided by 2 for the second. The adult (third) life stage remains untouched.
