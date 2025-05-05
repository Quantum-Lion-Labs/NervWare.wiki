# Grips Introduction
Grips in NervBox are very useful for creating detailed interactable props. Given their detail, they are a bit complicated, and may change in the future. As such, be prepared to have to re-upload your mods with grips, given there are breaking changes.

Currently in NervBox, we offer 4 grip types:
- Point Grip: A grip that is set at a fixed position and rotation. For example, the trigger grip of a pistol. These grips can be flipped along different axis's if necessary. It is recommended to use a handpose with these.
- Generic Grip: A grip that can be grabbed from anywhere, with procedural posing. Generic grips can be on individual colliders or on the root of objects, allowing the objects to be grabbed from any position or rotation. When the player hand searches for grips, these grips are scored lower than all of the other grips. For example, if a point grip was in the same place as a generic grip, the point grip would be prioritized.
- Cylinder Grip: A grip that can be grabbed anywhere along a line. The rotation of the hand is constrained to be parallel with the line. An example usage of this grip would be the handle of a sword.
- Sphere Grip: A grip that represents a sphere. The hand is rotated and positioned relative to the center of the sphere. An example usage of this grip would be a basketball.
Shown below is the generic grip component.

![image](https://github.com/user-attachments/assets/71e5e8cf-223b-4f40-9fc8-08e659a15afa)

If there are any additional grip types that you feel would be beneficial to NervBox, please contact the team!

## Properties of all Grips

All grips share several fields. The first major settings group is the interaction settings:


## Generic Grip

## Point Grip

## Cylinder Grip

## Sphere Grip

## Using Handposes

