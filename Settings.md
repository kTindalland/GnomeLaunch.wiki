# This sections documents what settings are stored and how each one is stored.
***

## Colour Schemes
In the settings there will be a label called 'colour schemes' with an integer value. This integer value is the amount of colour schemes that there are saved. This is to make sure that the main program reads the correct amount of colour schemes in.

_Example_
> 'colour schemes', 2

Each colour scheme is stored as its name, followed by 15 integer values. These values denote the rgb code of each colour in the scheme. The colours are stored in this order: Background, Outline, On, Off, Text.

_Example_
> 'light', 54, 65, 86, 33, 45, 64, 214, 104, 83, 125, 78, 87, 255, 255, 255
***