<p>
<h1 align=center><strong>Rubeus: Window Component</strong></h1>
<p/>

<p align=center>
Created by SDSLabs with :heart:
</p>

The Rubeus Engine's Window Component works as a wrapper outside GLFW's windows generation system. Since Awerere (Rubeus' physics engine) also uses the screen aspect ratio of the generated window, we always expect users to use 16:9 aspect ratio setting. However, in the future support will be added for the user to handle the window generation themselves if they need to. 

Currently, Rubeus defaults to a 720p window which is non-resizeable and runs strictly at 60 fps. Multiple monitors are currently not supported.

## How to use the Window Component?

As of now, window generation is completely on the `REngine` constructor. Support will be added in the future for a more customized control over the window. All basic manipulations possible on the window as of v1.0 are documented [here](https://blog.sdslabs.co/Rubeus/html/class_rubeus_1_1_graphic_components_1_1_r_window_component.html).

## Contributor's Guide

The Window Component present in Rubeus is subjectively "hard-coded" in the Rubeus engine because Awerere expects the window to be present in a specific state before it starts calculating collision. More information on this: **[[Awerere: The Physics Engine]]**