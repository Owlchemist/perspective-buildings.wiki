# Custom modded behavior vs default behavior
By default, this mod will apply the offsetting component to ThingDefs and give it _standard offsets_ (0, 0, ±0.2). Specifically, these conditions must be met to be given a component:
1. If the _ignore = false_ flag is set, the subsequent rules will be waived.
2. Must be a building
3. Must not have linked graphics (like walls)
4. Must have hitpoints
5. Cannot produce power

It may also allow mirroring if either are true:
* The building is not rotatable and the _mirror_ does not equal false
* The building is rotatable and _mirror_ is set to true

# Guide to custom behavior
This wiki explains how other modders can add offsets to their own assets. I recommend using [_MayRequire_](#full-example) directly within the definition itself, as this in-line patching is easiest to do, and more lightweight to load.

```xml
<modExtensions>
	<li MayRequire="owlchemist.perspectivebuildings" Class="Perspective.Offsetter">
		<offsets>
			<li>(0, 0, 0.5)</li>
			<li>(0, 0, -0.5)</li>
		</offsets>
	</li>
</modExtensions>
```

This is a minimal example of how to add some custom offsets. The following nodes are available for additional behavior:

* **offsetType**: Controls the offsets list behavior, as defined:
  * _Normal_: _(default)_ The list of offsets is treated literally, and the _Adjust_ gizmo just cycles through them.
  * _Four_: Only one offset should be defined. This offset is applied in the four cardinal directions.
  * _Eight_: Only one offset should be defined. This offset is applied in all 8 directions (cardinal and corners).

* **offsets**: The instructions for _offsetType_ to use. By default, if no custom behavior is defined, the two standard offsets given are _(0, 0, 0.2)_ and _(0, 0, -0.2)_.

* **mirror**: Controls mirroring behavior:
  * _Normal_: _(default)_ Allow the mod to automatically determine if this building should have a mirroring gizmo.
  * _True_: Force-enable mirroring gizmo, even if the building would not normally have this.
  * _False_: Force-disable mirroring gizmo, even if the building would normally not have this.

* **ignore**: Used for general override:
  * _Normal_: _(default)_ Standard offsets will be applied if all conditions are met.
  * _False_: Completely exclude this building from this mod. However, this value will automatically be defaulted to if the extension is entirely empty, [for example](#examples).

# Examples
This is a shortcut to just completely exempt this def from the mod.
```xml
<modExtensions>
	<li MayRequire="owlchemist.perspectivebuildings" Class="Perspective.Offsetter" />
</modExtensions>
```

This could be used to remove the mirror gizmo in case it's showing up when you don't want it to, like example on perfectly symmetrical graphics.
```xml
<modExtensions>
	<li MayRequire="owlchemist.perspectivebuildings" Class="Perspective.Offsetter">
		<mirror>False</mirror>
	</li>
</modExtensions>
```

This is similar to the _standard offset_, except it allows all 4 directions. It also has a unique offset of -0.05 on the y axis. This was used for chairs, in order to allow the chair to tuck underneath tables.
```xml
<modExtensions>
	<li MayRequire="owlchemist.perspectivebuildings" Class="Perspective.Offsetter">
		<offsetType>Four</offsetType>
		<offsets>
			<li>(0.2, -0.05, 0.2)</li>
		</offsets>
	</li>
</modExtensions>
```



# Full example
This shows a full XML definition and how _MayRequire_ can be used for in-line patching.
```xml
<ThingDef ParentName="CeilingLightBase">
	<defName>Owl_CeilingLight</defName>
	<label>ceiling light</label>
	<description>An electrical standing lamp that lights an area. People need light to move and work at full speed.</description>
	<graphicData>
		<texPath>Things/Building/Furniture/CeilingLight</texPath>
		<color>(1,1,1,0.35)</color>
		<shaderType>Transparent</shaderType>
	</graphicData>
	<comps>
		<li MayRequire="oskarpotocki.vanillafactionsexpanded.core" Class="VanillaFurnitureExpanded.CompProperties_RandomBuildingGraphic">
			<randomGraphics>
				<li>Things/Building/Furniture/CeilingLight</li>
				<li>Things/Building/Furniture/Techist_CeilingLight</li>
				<li>Things/Building/Furniture/Square_CeilingLight</li>
			</randomGraphics>
		</li>
		<li Class="CompProperties_Glower">
			<glowRadius>12</glowRadius>
			<glowColor>(217,217,208,0)</glowColor>
		</li>
	</comps>
	<modExtensions Inherit="False">
		<li Class="CeilingUtilities.CeilingFixture" />
		<li MayRequire="owlchemist.perspectivebuildings" Class="Perspective.Offsetter">
			<mirror>False</mirror>
			<offsetType>Eight</offsetType>
			<offsets>
				<li>(0.5, 0, 0.5)</li>
			</offsets>
		</li>
	</modExtensions>
</ThingDef>
```