## Misc Function Documentation
Documentation for functions inside vex_main, which aren't in a large enough category for their own pages.

## Expression2

### ![xrd] = rangerOffsetManual(![v] pos, ![v] end_pos, ![r] filter)
Manually does a ranger trace, without using the ranger filter system.  
Returns the ranger.

### ![n] = rangerSetFilter(![r] filter)
Sets the filter that will be used by future E2 rangers in the chip.  
Returns 1 or 0 for whether it successfully set the ranger filter.

### ![n] = canHideChatPly(![e] ply)
Returns 1 or 0 for whether this player has their convars set to allow you to hide their chat.  
By default everyone has it set to be able to hide their chat.  
Note that they can see that you hid their chat.

### hideChatPly(![e] ply, ![n] hide)
Like hideChat(![n]), however it allows you to hide a certain players chat, assuming you have permission to, See canHideChatPly.
Note that they can see that you hid their chat, so don't try and abuse this.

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

