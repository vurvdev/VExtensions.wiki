Last updated for version v0.3.1

## Main Info
This is a sub-addon in VExtensions that allows you to interface with [VRMod](https://steamcommunity.com/sharedfiles/filedetails/?id=1678408548).  
If you find any bugs, please report them to the [**Issues**](https://github.com/Vurv78/VExtensions/issues) page.

# Documentation

## Functions

### ![n] = ![e]:isPlayerInVR()
Returns 1 if a player is in VR or not, else 0.

### ![n] = ![e]:usingEmptyHandsVR()
Returns 1 if a player is using empty hands in VR or not, else 0.

### ![v] = ![e]:getHMDPosVR()
Returns the vector position of the head mounted device (the vr headset) of a player using VR.

### ![a] = ![e]:getHMDAngVR()
Returns the angle of the head mounted device (the vr headset) of a player using VR.

### ![v] = ![e]:getLeftHandPosVR()
Returns the vector position of the player's left hand in VR.

### ![v] = ![e]:getLeftHandAngVR()
Returns the angle of the person's left hand in VR.

### ![v] = ![e]:getRightHandPosVR()
Returns the vector position of the player's right hand in VR.

### ![a] = ![e]:getRightHandAngVR()
Returns the angle of the player's right hand in VR.

## RunOn Events

### runOnVREnter(![n] enable)
If enable is not 0, the chip will start running on people entering VR.  
If enable is 0, stops running on those events.

### ![n] = vrEnterClk()
Returns whether the chip was called on a vrEnter event.  
Use vrEnterPly to get the player.

### ![e] = vrEnterPly()
Returns the player to enter vr whom caused the vrEnter event.

### runOnVRExit(![n] enable)
Sets the chip to run on people exiting vr, if enable is not 0.
If enable is 0, stops it from running on those events.

### ![n] = vrExitClk()
Returns whether the chip was run on a vr exit event.  
Use vrExitPly to get the player.

### ![n] = vrExitPly()
Returns the player to exit vr, causing the vr exit event.

### runOnVRPickup(![n] enable)
If enable is not 0, sets the chip to run on players in VR picking up a prop.  
Else, stops it from running on those events.

### ![n] = vrPickupClk()
Returns whether the chip was called on a vr pickup event.  
Use vrPickupPly to get the player, vrPickupEnt to get the prop.

### ![e] = vrPickupPly()
Returns the player to pickup a prop in vr, causing the prop pickup event.

### ![e] = vrPickupEnt()
Returns the prop that was picked up by vrPickupPly.

### runOnVRDrop(![n] enable)
If enable is not 0, sets the chip to run on players in VR dropping a prop.  
Else, stops it from running on those events.

### ![n] = vrDropClk()
Returns whether the chip was called on a vr prop drop event.  
Use vrDropPly to get the player, vrDropEnt to get the prop.

### ![e] = vrDropPly()
Returns the player who dropped a prop in vr, causing the prop drop event.

### ![e] = vrDropEnt()
Returns the prop that was dropped by vrDropPly.

<!-- Generic Type Icons / Links for VExtensions v2.1 -->
[e]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-Entity.png
[v]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-Vector.png
[v2]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-Vector2.png
[a]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-Angle.png
[t]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-Table.png
[n]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-Number.png
[s]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-String.png
[r]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-Array.png
[m]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-Matrix.png
[xco]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-ComplexNumber.png
[xwm]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-Matrix.png
[xwl]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-WireLink.png
[xrd]: https://raw.githubusercontent.com/wiki/wiremod/wire/Type-RangerData.png
[url-whitelist]: https://github.com/Vurv78/VExtensions/blob/master/lua/entities/gmod_wire_expression2/core/custom/sv_webmaterials.lua#L25 

# Example Todo, Feel free to post one in our discussions to have it be put here!
See more in-depth examples in our [**Discussions**](https://github.com/Vurv78/VExtensions/discussions)