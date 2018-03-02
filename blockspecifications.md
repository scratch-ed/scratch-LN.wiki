- template: 
    - list of strings to recognice when going from text to blocks
        - the first one will be used in the reverse operation to generate text from blocks
    - string 
- description: blockly/scratch stuff to generate block
- converter: function object that is able to generate the xml for this block. (mostly universal block converter, only special cases this will be different)
- predicate: (optionally) only use the blockconverter when the predicate is true.
    - atm this has to be defined in order. The order in which the specification are defined deteremine the order in which the predicates are checked. (probably todo)
example:
```
{
    "template": ["test","test2"],      OR     "template": "test",
    "description": {
        "type": "looks_gotofrontback",
        "args": [{"type": "field_dropdown", "name": "FRONT_BACK", "options": [["front", "front"], ["back", "back"]]}],
        "shape": "statement"
    },
    "converter": universalBlockConverter,
    "predicate": (ctx,visitor) => {
            let arg = visitor.getString(ctx.argument[0]);
            return (arg === 'front' || arg === 'back') ;
        }
}
```