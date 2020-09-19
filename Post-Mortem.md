# Island Not Found - A Post-Mortem

## Ray Marching

The game is rendered primarily using a technique called "ray marching" or "sphere tracing". This is where you define the world as a mathematical function representing a distance to the nearest geometry. It is much more inefficient (in processing) than standard polygonal rasterization, but appears to be much more efficient in code size.

The Art of Code on youtube has a great introduction: [Ray Marching for Dummies!](https://www.youtube.com/watch?v=PGtv-dBi2wE).

You can see a lot of amazing examples of the technique on [Shadertoy](https://www.shadertoy.com/).

Earlier in the year we were working on a demo using these techniques and had learnt a lot. The demo never got completed as coronavirus hit and we lost all motivation when the party ([Revision](https://2020.revision-party.net/start)) became online-only.

However, with what we had learned, Salvatore suggested we should use the techniques for our next js13k entry and try to blow everyone's mind with what's possible within the size limit.

## Before Day 1

Knowing that we would be using a very large shader for all of our rendering, Salvatore has been looking at shader minification. He built [spglsl](https://github.com/SalvatorePreviti/spglsl) which would later become an integral part of our build pipeline.

## Ideas

We met up on day 1 after the theme (404) was announced and began deciding what we should build. 

The general linking of these things from 404 was ideas about finding things, being lost, Lost (the TV series), not knowing where you are. Combined with what we knew was possible with ray marching techniques, we settled on a Myst style adventure game on an island. Some sketches of what the island could look like and the idea for the start of the game (waking up in a Prison, finding a key to get out)

## First Code

Salvatore set up a development & build framework for us. It showed the FPS, rendering and debug information while playing. It also had a Vector library and rudimentary camera controls so that we could start to build geometry and move around it. The build step also minified the code and shaders and output a final zopfli zipped bundle and the size we had available.

Since we had to make an island, we decided to work on that first. Salvatore was to work on building a height map, while Ben worked on the rendering side.

Ben initially used a downloaded island heightmap image and got that rendering

<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-16-island-first-render.jpeg" alt="First render of an Island" width="500px" />

_First rendering based on a heightmap image_


Salvatore was working on using FBM noise to generate an island height map procedurally. We flip-flopped between generating it within the main shader and generating it in javascript. Generating it within the shader seemed to be too slow as you need to recalculate all the noise every iterations of the ray-march loop, of which there can be hundreds per pixel. Generating it in javascript seemed to require too much code. In the end Salvatore settled on generating a heightmap texture with a shader and passing that to the main render shader, so we only needed to generate the texture once.

<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-18-island-generated-heightmap.jpeg" alt="Early heightmap generation" width="500px" />

_An early render based on Salvatore's heightmap code_

## Geometry

Ben's primary role was creating geometry for the game. Armed with the simple primitives of Sphere, Cuboids and Cylinders, the first thing he built was a bridge that could be rendered with a customisable number of "segments". The bridge is made our of just cylinders and cuboids. We use a technique possible in raymarching to divide the world up and repeat geometry efficiently, essentially performing a "modulus" on the world position so that it repeats.

<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-17-bridge-1.jpeg" alt="Bridge geometry" width="400px" />
<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-17-bridge-2.jpeg" alt="Bridge geometry" width="400px" />

_The first version of the bridge_ 
[Bridge code](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/shaders/fragment.frag#L309-L325)

We had an idea to make things quite "brutalist" - concrete and simple structures. This fits well with ray marching and our aesthetic preferences. The next thing Ben designed was an early version of the radio antenna/satellite dish structure. The antenna is build with a sphere that has been cut part-way up to produce the dish, along with some additional cylinders, sphere and a cuboid for the main structure.

<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-18-antenna-1.jpeg" alt="Antenna 1" width="400px" />
<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-18-antenna-2.jpeg" alt="Antenna 2" width="400px" />

_The first version of the antenna, set in the first version of the island heightmap_
[Antenna code](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/shaders/fragment.frag#L380-L421)


## The Sea

Salvatore did all the work on the sea.

The sea is a flat axis-aligned plane. We lift the sea up and down entirely in order to simulate waves.

Because it is a flat plane, it is easier and cheaper to ray-trace rather than ray-march. So we in fact calculate the sea separately from the rest of the geometry.

We then take the closer of (geometry, sea) and render that. Where they are very close together we render the sea with some transparency.

**(Salvo: describe the sea algorithm here!)**


## Colours & Textures

The colours of the island are simply based on the normal and altitude of the render point. we mix between green and brown based on the dot-product of the normal to the vertical (essentially: more flat = more green, the more vertical = more brown) We then mix this with a sand colour based on the altitude (y-axis) of the point.

We also add some noise (we have a texture passed into the shader for generic noise) in order to make it a bit more interesting

<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-26-island.jpeg" width="500px" alt="Island heightmap with texture">

[Code for the terrain texturing](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/shaders/fragment.frag#L900-L904)

Other colours/materials are defined by a global variable that is updated based on the object that is nearest as the ray is marched. The noise texture is also used to provide a concrete-style effect on the structures. 

[Code for the various geometry colours](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/shaders/fragment.frag#L911-L921)


## More geometry

Ben did most of the work on the geometry
(write about the prison, oil rig, the monument, the guard tower, the antenna console, the submarine)


## Collision Detection

Collision detection was mostly achieved by both Salvatore and Ben during live pairing sessions, and then iterated upon separately.

Salvatore initially set up the code infrastructure so that we could separately render a smaller texture based on the distance function in the shader. After a lot of trial and error, we decided to render a 128x128 image which is a Cylinder of points around the player, representing the distance from nearest object.

Based on the center 64 rows of this texture we analyse it and push the camera away from anywhere that is intersecting with geometry.  
Based on the bottom 32 (actually the top 32 because the texture appears inverted) rows of this texture, we calculate how close we are to the ground and push the player either downwards or upwards.

[Collision Shader code](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/shaders/fragment.frag#L965-L972)  
[Collision Resolution code](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/collider.ts#L56-L94)

**(TODO: Describe the float packing/unpacking?)**

## Gameplay

(how the gameplay works, animations & game objects)

## the mini-game

(how we did the mini-game)

## The music

(write about soundbox)

## Render Optimisations

(iteration counts etc)

## Code size optimisations

(minifications, spglsl, prefixing object properties with underscore)