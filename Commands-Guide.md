Are you new to VirtualShip, and want to learn the commands? Or are you confused about the commands (not likely at all)? This Commands Guide will serve as a quick reference page that you can refer to. _Please note that all of the below commands work on any package, except when exceptions are listed_. Let's get started!

# Order

As you learned (or will learn) in the Terminology Guide, an order is basically a command used to install a package. For example, if you wanted to install ```a52dec``` on your device, you would run:
```
ship order a52dec
```
This works for any package. There are no exceptions: the only thing that I need to mention is, that the following will not work:
```
ship order ship
```
For obvious reasons. Do not get this confused with refurbishing!

# Refurbish

This has no restrictions or exceptions whatsoever. Period. A refurbish is basically an update. For example, if you wanted to update ```a52dec``` to the newest version, you would run:
```
ship refurbish a52dec
```
Or, if you wanted to refurbish VirtualShip itself, you could run:
```
ship refurbish ship
```
And it will work! 

# Return

The final command available in VirtualShip is the return command. It is used to return a product: to uninstall a package. For example, if you wanted to uninstall ```a52dec```, you would run:
```
ship return a52dec
```
As with the order command, you cannot do the following:
```
ship return ship
```
Which also has obvious reasons why.