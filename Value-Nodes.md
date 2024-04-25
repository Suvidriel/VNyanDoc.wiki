# Value and Operation Nodes
These are nodes specific to Value socket operations, and will generally not have the yellow trigger wiring sockets. Instead, there will be value input and output socket to continue passing along the data.

## Blendshape Constraint
Decreases the value of constrained blendshapes by the amount of the constraint blendshape.
- **Blendshape Constraint** - (text) - Name of the constraint blendshape 
- **Constrained List** - (text) - a semi-colon delimetered list of blendshapes that will be constrained by the constraint blendshape (set above)

## Blendshape Mapper
Copies source blendshape value to target blendshape value with specific multiplier. Values will be clamped between 0 and 100
- **Source Blendshape** - (text) - Blendshape that will be copied.
- **Target Blendshape** - (text) - Blendshape that will received the copied blendshape value with a multiplier.
- **Multiplier** - (decimal) - Multiplier to scale the Source blendshape by.

## Blendshape Priority
Takes semi-colon delimetered list of blendshapes in priority order. The highest priority non-zero blendshape will retain it's value while the rest will have that value subtracted. Blendshapes listed first in the list will have higher priority.

Can be used to create different sets of blendshape toggles.
- **Blendshape Priority List** - (text) - a semi-colon delimetered list of blendshapes.

## Decimal to Number
Converts decimal value to number value

## Number to Decimal
Converts number value to decimal value

## Param to Decimal
Converts number parameter to decimal value
- **Number Param name** - (text) - Number parameter name to be converted. Note that this node can *either* have a text value socket wired in with the parameter name, or have the parameter name put in the input field.