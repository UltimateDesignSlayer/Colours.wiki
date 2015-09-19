# Colour Builder JS

**File: colour_factory.js**

##Constructor
The colour builder JS file is in charge of reading an object which contains 1 sub-object per colour with properties of the colour name and hex code. 

Example of the object to be fed into the colour builder:
- Parent Obj
    - Red
        - Hex
        - Name
    - Blue
        - Hex
        - Name

Each colour is looped through and fed into the colour builder.

##Prototypes
###clickEvent()
This specifies what happens when a colour is clicked.

###createSquare()
This creates the colour elements - a div which has the hex code taken from the colour object and used in inline CSS. 

