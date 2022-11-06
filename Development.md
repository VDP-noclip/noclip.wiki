This page will describe some of our main components and the structure of the Unity project.

# Handling noclip 

## Noclip objects

Each noclip object has the following characteristics:

1. The _NoclipObject_ tag
2. A component script that inherits from `BaseNoclipObjectController.cs`
3. The coontroller script must implement the `Noclip()` function, which switches from noclip mode to normal mode, and vice-versa

## Noclip manager

We rely on the `NoclipManager.cs` component to enable/disable noclip mode. This script is a component of `AllPlayer` prefab, but in the future it could be given to an empty object in the scene.

The roles of this component are the following.

**Storing a reference to all the noclip objects**

This class has a reference to all the noclip objects. It exploits the _NoclipObject_ to fetch all of them.

**Enable/Disable Noclip mode**

Using the reference to the noclip objects, it can loop over all of them and call their `Noclip()` method, which makes them switch between normal mode and noclip mode.

**Understand noclip status**

- It stores the booleans which tell the game if the player can switch into noclip mode or exit from noclip mode. 
- It stores a boolean that tells the game if we are in noclip mode or not (issue [#50](https://github.com/VDP-noclip/noclip/issues/50)).

## How to add a new noclip object?

This is easy, add a new prefab that respects the characteristics of a noclip object (the ones detailed above) and drag the prefab into the scene. 

In particular, to implement a noclip object with a mode that is not present in the code (e.g., an object with a hole?), you must implement a child of `BaseNoclipObjectController.cs` and give it to an object with the `NoclipObject` tag!