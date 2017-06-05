Energy is a crucial part of the API. The API does not provide a way to hold energy (apart from coFH Redstone Flux) but does allow easy integration between **most** tech mods. 

## Storing Energy
Energy can be stored using many different methods. You could use the [Forge Energy](https://github.com/MinecraftForge/MinecraftForge/tree/babe0c2d539cd99c27233ea42962d5df0333d87e/src/main/java/net/minecraftforge/energy) (built in in the forge 1.9.4 onwards) or you could use [Tesla](https://github.com/Darkhax-Minecraft/Tesla/) and you can also use the [coFH Redstone Flux API](https://github.com/CoFH/RedstoneFlux-API/) which is built in, in the API. Whatever you use, the concept is simple:
* Have a "Energy Storage" which holds the energy
* Either add a capability for that storage or use interfaces on the actual tile entity class

Now all of this can also be applied to items as well but it is probably better to take a look at the API's github on how to do so.

_Note - This might be updated in the future to actually show how to store energy with each different API_

## Showing Energy
All tile entities which hold energy typically want a way to display their energy. The best way to achieve this is through the use of the [EnergyBar](https://github.com/CJMinecraft01/CJCore/blob/master/src/main/java/cjminecraft/core/client/gui/EnergyBar.java) class. This class acts as a button and I'll explain why. One of the fundamental reasons I created this API was to aim to fix a problem I've encountered before, lot's of mods use lots of different API's, I wanted to be able to make a bridge between all of these. So what I did was created a way to have different [EnergyUnits](https://github.com/CJMinecraft01/CJCore/blob/master/src/main/java/cjminecraft/core/energy/EnergyUnits.java) which converts the energy to the appropriate unit. Just by clicking on the [EnergyBar](https://github.com/CJMinecraft01/CJCore/blob/master/src/main/java/cjminecraft/core/client/gui/EnergyBar.java) you can cycle the unit which will update a configuration file. This will allow for you to easily display energy in a way which suits you best. Either in one of the internal energy units or your own which you can code. The internal energy units are as follows:
* Minecraft Joules
* Forge Energy
* Redstone Flux
* Tesla
* Joules
* Energy Unit (IC<sub>2</sub>)

Each unit has a colour and will be shown in the energy bar represented by the chosen colour. Clicking will just cycle the unit.
Now a few methods you will need to use to get your energy bar working:
In your gui class, you will need the ```initGui``` method where you just add the button to the list of buttons which (quite respectively) is called ```buttonList```. Now to make the cycle work, you need to add the ```actionPerformed``` method which will allow you to check if your energy bar has been clicked and then call the ```energyBar.actionPerformed``` method. Everything else is handled respectively.
Now that all of the actual rendering functionality is working, we need to now set the energy and capacity for the [EnergyBar](https://github.com/CJMinecraft01/CJCore/blob/master/src/main/java/cjminecraft/core/client/gui/EnergyBar.java). To do this just do ```energyBar.updateEnergyBar``` which takes in the energy and capacity respectively. Unfortunately, majority of the time, your energy will be server side, however this can be synced to the client which will be covered later on.

## Syncing server side data to the client
TODO
***
