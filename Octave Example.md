# Exported stability derivatives

## Dove example

I load the Dove (stock) aircraft in a sandbox game. I cannot get it to orbit (lack of skill) and also I think it is a bit difficult to handle, even during the take-off roll. Yet the Dove is a fine high altitude cruise aircraft, so let us say I want to fly the Dove in this role.

Now, I wish to modify the Dove so that it is easier for me to handle, and when doing so I would like to know how much efficiency is lost due to my modifications. So in this case I will compare the drag at some typical cruise flight speed and altitude - say mach .70 at 12km.

### Export values from the editor

First thing first. I export the relevant cruise flight values (stability derivatives) for the stock Dove aircraft. I make sure to raise the gear (with the button in the FAR Panel), type 12 for altitude and 0.7 for speed and click the "Export Stability Derivatives" button.

![Dove, stock](http://www.act-consult.net/Rodhern/Games/KSP/Temp2/P1(dove-stock).jpg)

Now I go ahead and modify the craft. In this case I extend the nose section and replace the fancy canards with some fins mounted at a fixed angle. I remember to give the craft a new name, "Dove-L1". I am aware that my modified craft will be more draggy than the stock Dove, but by how much? We will find out soon enough. Again I click the "Export Stability Derivatives" button.

![Dove-L1](http://www.act-consult.net/Rodhern/Games/KSP/Temp2/P1(dove-l1).jpg)

How about if I extend the nose section even more. Is that going to make the craft better or worse? Oh well, I will just make a "Dove-L2" and see. Still with the gears raised at 12 km and mach 0.7 I again click the export button.

![Dove-L2](http://www.act-consult.net/Rodhern/Games/KSP/Temp2/P1(dove-l2).jpg)

### Import values to Octave

From the [Octave](https://www.gnu.org/software/octave/) command line you can issue a load command to load the exported stability derivatives. You can pass the full path of the text file, which is probably the easiest. In the image below however, I used a shorter path to better show what is going on.

![Octave, load](http://www.act-consult.net/Rodhern/Games/KSP/Temp2/Octave_load.jpg)

The result of the load command is that we now have a data structure (a cell array) named 'data' (the name is hardcoded in the text file). The structure is 3 elements long (think of 'data' as a list), because I pressed the export button three times. To completely clear the exported variables simply delete the text file. Also you can of course rename the text file to start afresh without loosing your exported data.

### Manipulate loaded data

We access the loaded data like in this image.

![Octave, name](http://www.act-consult.net/Rodhern/Games/KSP/Temp2/Octave_name.jpg)

Or as in this image, where I have exported an additional three variable sets, this time for mach 1.25, in order to have some more data to show. If I do not do anything else the export button in the editor will append new results to the text file. The only way to delete results is to do it by hand.

![Octave, fuel](http://www.act-consult.net/Rodhern/Games/KSP/Temp2/Octave_fuel.jpg)

The conclusion in this case is that my modified crafts, Dove-L1 and Dove-L2, are quite a lot less efficient than the stock Dove. Oh well, if I crash them less often that might just be the price I have to pay.
