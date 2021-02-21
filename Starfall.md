Last updated for version v0.3.2

## Main Info
This is the page where all of the documentation on Starfall functions is.
If you find any bugs, please report them to the [**Issues**](https://github.com/Vurv78/VExtensions/issues) page.

# Documentation

## Functions

### playerex.lua (SHARED Module)
```lua
    --- Sets the angle of the player's view (may rotate body too if angular difference is large)
    -- [VExtensions]
    -- @shared
    -- @param Angle angle to set player's eye angles to.
    function player_methods:setEyeAngles(ang)
        ...
    end
```

```lua
    --- Returns whether the player trusts player ply.
    -- Behaves like prior wiremod before Sparky nerfed it so you couldn't get the friends of people you weren't friends with.
    -- [VExtensions]
    -- @shared
    -- @param Player ply to check if player trusts.
    -- @return bool Whether player trusts player "ply".
    function player_methods:trusts(ply)
        ...
    end
```

### printlocal.lua (CLIENT Module)

```lua
    --- If the LocalPlayer has vextensions.printLocal enabled, prints to their chat.
    -- This uses chat.AddText.
    -- [VExtensions]
    -- @param ... Varargs of any type, use colors before variables to change the color of those variables as strings.
    function builtins_library.printLocal(...)
        ...
    end
```

```lua
    --- Returns the max amount of characters and arguments you can use in a printLocal call.
    -- Internally looks at the convars vex_printlocal_argmax and vex_printlocal_charmax.
    -- [VExtensions]
    -- @return number Max amount of characters in total you can use in a printLocal call.
    -- @return number Max amount of arguments you can use in a printLocal call.
    function builtins_library.printLocalLimits()
        ...
    end
```

```lua
    --- Returns whether you can printLocal.
    -- This only returns the burst limit and not whether the user has printLocal enabled.
    -- If you want to check if they have it enabled, see hasPermission and the vextensions.printLocal permission.
    -- [VExtensions]
    -- @return bool Whether you can call printLocal.
    function builtins_library.canPrintLocal()
        ...
    end
```


<!-- Generic Type Icons / Links for VExtensions v2 -->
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
[url-whitelist]: https://github.com/Vurv78/VExtensions/blob/master/lua/entities/gmod_wire_expression2/core/custom/sv_webmaterials.lua#L25 

See more in-depth examples in our [**Discussions**](https://github.com/Vurv78/VExtensions/discussions)