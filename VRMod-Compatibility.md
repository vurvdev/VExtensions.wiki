# VRMod Core

## Main Info
This is an extension for expression2 and starfallex that adds functions that allows you to use VRMod functions
TODO: This page

## Documentation

E2:
```golo
desc("isPlayerInVR(e:)","Returns 1 or 0 for if ply is in VR")
desc("usingEmptyHandsVR(e:)","Returns 1 or 0 for if ply is using empty hands in VR")

desc("getHMDPosVR(e:)","Gives vector position of HMD(head mounted display) of player in VR")
desc("getHMDAngVR(e:)","Gives angle of HMD(head mounted display) of player in VR")

desc("getLeftHandPosVR(e:)","Returns vector position of player in VR's left hand")
desc("getLeftHandAngVR(e:)","Returns angle of player in VR's left hand")

desc("getRightHandPosVR(e:)","Returns vector position of player in VR's right hand")
desc("getRightHandAngVR(e:)","Returns angle of player in VR's right hand")
```

StarfallEx:
```lua
    --- Returns if the player is in VR.
    -- @param Player player
    -- @shared
    -- @return True if player is in VR
    function vrmod_lib.isPlayerInVR(ply)
        return vrmod.IsPlayerInVR(getply(ply))
    end

    --- Returns if the player is using empty hands
    -- @param Player player
    -- @shared
    -- @return True if player is using empty hands
    function vrmod_lib.usingEmptyHands(ply)
        return vrmod.UsingEmptyHands(getply(ply))
    end

    --- Returns vector HMD pos
    -- @param Player player
    -- @shared
    -- @return Vector HMD Pos
    function vrmod_lib.getHMDPos(ply)
        return vwrap(vrmod.GetHMDPos(getply(ply)))
    end

    --- Returns angle HMD angle
    -- @param Player player
    -- @shared
    -- @return Angle HMD Angle
    function vrmod_lib.getHMDAng(ply)
        return awrap(vrmod.GetHMDAng(getply(ply)))
    end

    --- Returns vector and angle HMD pose.
    -- @param Player player
    -- @shared
    -- @return Vector, Angle
    function vrmod_lib.getHMDPose(ply)
        local v,a = vrmod.GetHMDPose(getply(ply))
        return vwrap(v),awrap(a)
    end
    --- Returns player's left hand pos.
    -- @param Player player
    -- @shared
    -- @return Vector left hand pos
    function vrmod_lib.getLeftHandPos(ply)
        return vwrap(vrmod.GetLeftHandPos(getply(ply)))
    end
    --- Returns player's left hand ang.
    -- @param Player player
    -- @shared
    -- @return Angle left hand pos
    function vrmod_lib.getLeftHandAng(ply)
        return awrap(vrmod.GetLeftHandAng(getply(ply)))
    end
    --- Returns vector and angle left hand pose.
    -- @param Player player
    -- @shared
    -- @return Vector, Angle
    function vrmod_lib.getLeftHandPose(ply)
        local v,a = vrmod.GetLeftHandPose(getply(ply))
        return vwrap(v),awrap(a)
    end
    --- Returns vector ply's right hand pos.
    -- @param Player player
    -- @shared
    -- @return Vector right hand pos
    function vrmod_lib.getRightHandPos(ply)
        return vwrap(vrmod.GetRightHandPos(getply(ply)))
    end
    --- Returns ply's right hand angle.
    -- @param Player player
    -- @shared
    -- @return Angle right hand angle
    function vrmod_lib.getRightHandAng(ply)
        return awrap(vrmod.GetRightHandAng(getply(ply)))
    end
    --- Returns vector and angle HMD pose.
    -- @param Player player
    -- @shared
    -- @return Vector, Angle ply's right hand pose.
    function vrmod_lib.getRightHandPose(ply)
        local v,a = vrmod.GetRightHandPose(getply(ply))
        return vwrap(v),awrap(a)
    end

    --- Called when a player enters VR
	-- @name VRMod_Start
    -- @class hook
    -- @shared
    -- @param Player player

    --- Called when a player exits VR
	-- @name VRMod_Exit
	-- @class hook
    -- @shared
    -- @param Player player

    --- Called when a vr player picks up an entity.
    -- Return false on the server to block the action. Only works on yourself.
	-- @name VRMod_Pickup
	-- @class hook
    -- @shared
    -- @param Player player, Entity pickedup

    --- Called when the vr player drops an entity.
	-- @name VRMod_Drop
	-- @class hook
    -- @shared
    -- @param Player player, Entity dropped
```