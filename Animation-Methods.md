# Introduction

The aim of slow glass is to show actions on the screen, albeit at a slow pace. Several different methods can be used to animate things on the screen, which can be combined for greater effect. The methods here are described from simple to complex.

All of the examples below assume a screen with dimensions 1920 x 1080 pixels and a plain grey background

# Static Objects Moving on the Screen

(By "static" here we mean that the object itself is unchanging but its position, size and orientation on the screen can change).

The process for static objects is quite simple:

1. Load the source image resource
1. Place a sprite in the start location at the desired size
1. Issues commands to change the position, size or rotation, over a certain period of time
1. Optionally, the sprite can then either be hidden (if it might be re-used) or removed completely

The "change" commands can use any trigger event, such as **begin** (to run when the scene starts) or **on key** to run when a key is pressed.

## Static Object Example

Let use consider a simple example:

```
scene plane-fly
    begin
        load plane1.png as plane
        place plane at 150,950,0 size 300,150

    after 3 seconds
        move plane to 2070,300 in 15 seconds
        resize plane to 200,100 in the same time

    after 20 seconds
        stop        
end scene
```

Hopefully the actions in this scene are fairly clear. When the scene is started a plane image appears in the lower left of the screen; after a few seconds it moves upwards and to the right, getting smaller.

[And yes, we could do this better, running along horizontally first, and no, it doesn't accelerate (a future expansion!) but this is intended to be a simple example.]

# Single Image Frame Animation

So our plane moved across the screen but the plane image itself never changed. What if we wanted the same motion but with a bird, flapping its wings as it moves? For this we can animate several frames all taken from the same image.

For this purpose we need a  