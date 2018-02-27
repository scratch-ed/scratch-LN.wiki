- template: 
    - list of strings to recognice when going from text to blocks
        - the first one will be used in the reverse operation to generate text from blocks
    - string 
- description: blockly/scratch stuff to generate block
- converter: function object that is able to generate the xml for this block. (mostly universal block converter, only special cases this will be different)
example:
```
{
    "template": ["test","test2"],      OR     "template": "test",
    "description": {
        "type": "looks_gotofrontback",
        "args": [{"type": "field_dropdown", "name": "FRONT_BACK", "options": [["front", "front"], ["back", "back"]]}],
        "shape": "statement"
    },
    "converter": universalBlockConverter
}
```