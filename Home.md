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
This wiki explains how other modders can add smoke fx to their own assets. I recommend using [_MayRequire_](#full-example) directly within the definition itself, as this in-line patching is easiest to do, and more lightweight to load.

```
<modExtensions>
	<li MayRequire="owlchemist.perspectivebuildings" Class="Perspective.Offsetter">
		<offsets>
			<li>(0, 0, 0.5)</li>
			<li>(0, 0, -0.5)</li>
		</offsets>
	</li>
</modExtensions>
```

This is a minimal example of how to add some custom offsets. 

* **offsetType**:
* **offsets**:
* **mirror**:
* **ignore**:

# Full example
...