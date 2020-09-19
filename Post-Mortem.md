# Island Not Found - A Post-Mortem

## Ray Marching [Salvatore and Ben]

The game is rendered primarily using a technique called "ray marching" or "sphere tracing". This is where you define the world as a mathematical function representing a distance to the nearest geometry. It is much more inefficient (in processing) than standard polygonal rasterization, but appears to be much more efficient in code size. Curved surfaces are easier to render with better fidelity and less overhead, since there is no triangulation involved.

The Art of Code on youtube has a great introduction: [Ray Marching for Dummies!](https://www.youtube.com/watch?v=PGtv-dBi2wE).

You can see a lot of amazing examples of the technique on [Shadertoy](https://www.shadertoy.com/).

Earlier in the year we were working on a demo using these techniques and had learnt a lot. The demo never got completed as coronavirus hit and we lost all motivation when the party ([Revision](https://2020.revision-party.net/start)) became online-only.

However, with what we had learned, Salvatore suggested we should use the techniques for our next js13k entry and try to blow everyone's mind with what's possible within the size limit.

## Before Day 1

Knowing that we would be using a very large shader for all of our rendering, Salvatore has been looking at shader minification. He built [spglsl](https://github.com/SalvatorePreviti/spglsl) which would later become an integral part of our build pipeline.

## Ideas

We met up on day 1 after work and after the theme (404) was announced and began deciding what we should build.

The general linking of these things from 404 was ideas about finding things, being lost, Lost (the TV series), not knowing where you are. Combined with what we knew was possible with ray marching techniques, we settled on a Myst style adventure game on an island. Some sketches of what the island could look like and the idea for the start of the game (waking up in a Prison, finding a key to get out)

## First Code [Salvatore]

Salvatore set up a development & build framework for us. It showed the FPS, rendering and debug information while playing. It also had a Vector library and rudimentary camera controls so that we could start to build geometry and move around it. The build step also minified the code and shaders and output a final zopfli zipped bundle and the size we had available.

## The island [Ben and Salvatore]

Since we had to make an island, we decided to work on that first. Salvatore was to work on building a height map, while Ben worked on the rendering side.

Ben initially used a downloaded island heightmap image and got that rendering

<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-16-island-first-render.jpeg" alt="First render of an Island" width="500px" />

_First rendering based on a heightmap image_


Salvatore was working on using FBM noise to generate an island height map procedurally. We flip-flopped between generating it within the main shader and generating it in javascript. Generating it within the shader seemed to be too slow as you need to recalculate all the noise every iterations of the ray-march loop, of which there can be hundreds per pixel. Generating it in javascript seemed to require too much code. In the end Salvatore settled on generating a heightmap texture with a shader and passing that to the main render shader, so we only needed to generate the texture once.

<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-18-island-generated-heightmap.jpeg" alt="Early heightmap generation" width="500px" />

_An early render based on Salvatore's heightmap code_

The final version of the terrain heightmap took 3 intense days of development, trying different algorithms and types of noise. In the end, a simplex noise paired with some manual adjustments and math tricks provided the best result. One key point is that once the terrain was marked as complete there was no way back, since is a fractal, the famous [https://en.wikipedia.org/wiki/Butterfly_effect](Butterfly Effect) would have prevented any change, forcing us to change again the positions of all the buildings over it.

## Chaos and noise [Salvatore]

To feed the island with a bit of entropy Salvatore used a pseudorandom generator to fill a texture with random data. We used that texture for several things, including the heightmap generation. An optimization trick used is to store in GBA channels the neighbour values of R so with a single texel fetch is possible to know what are the random values of the neighbour elements. Xoshiro pseudorandom generator was adopted because is very small in code size and provided best results compared to other tested algorithms.
Since the shape of the island depends precisely on all the pixels in this texture, we were very careful also during refactoring to not change the generated texture.

## Geometry [Ben]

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

## The Sea [Salvatore]

The sea is a flat axis-aligned plane. We lift the sea up and down entirely in order to simulate waves with sin(time).

Because it is a flat plane, it is easier and cheaper to ray-trace rather than ray-march. So we in fact calculate the sea separately from the rest of the geometry.

We then take the closer of (geometry, sea) and render that. Where they are very close together we render the sea with some transparency using the computed distance to drive the transparency.

The water surface color and normals are determined by a simple Fractional Brownian motion with few octaves, reducing the octaves the more a pixel is near the horizon, to optimize performance. The random texture is used to seed the FBm.

## Colours & Textures [Salvatore and Ben]

The colours of the island are simply based on the normal and altitude of the render point. we mix between green and brown based on the dot-product of the normal to the vertical (essentially: more flat = more green, the more vertical = more brown) We then mix this with a sand colour based on the altitude (y-axis) of the point.

We also add some noise with the noise texture in order to make it a bit more interesting

<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-08-26-island.jpeg" width="500px" alt="Island heightmap with texture">

[Code for the terrain texturing](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/shaders/fragment.frag#L900-L904)

Other colours/materials are defined by a global variable that is updated based on the object that is nearest as the ray is marched. The noise texture is also used to provide a concrete-style effect on the structures. 

[Code for the various geometry colours](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/shaders/fragment.frag#L911-L921)

## More geometry [Ben]

Ben did most of the work on the geometry
(write about the prison, oil rig, the monument, the guard tower, the antenna console, the submarine)

## Collision Detection [Salvatore and Ben]

We didn't know if this could work, we had an idea on how roughly this could be done but we did not have any idea if it could work.
Since day one, Plan B was to do a classic point and click adventure without freedom of movement if this was not possible to do.

We achieved our collision detection algorithm during a live pairing sessions, and then iterated upon separately.

Salvatore initially set up the code infrastructure so that we could separately render a smaller texture based on the distance function in the shader. After a lot of trial and error, we decided to render a 128x128 image which is a Cylinder of points around the player, representing the distance from nearest object.

Based on the center 64 rows of this texture we analyse it and push the camera away from anywhere that is intersecting with geometry.
Based on the bottom 32 (actually the top 32 because the texture appears inverted) rows of this texture, we calculate how close we are to the ground and push the player either downwards or upwards.

[Collision Shader code](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/shaders/fragment.frag#L965-L972)  
[Collision Resolution code](https://github.com/SalvatorePreviti/js13k-2020/blob/release-v1.0.1/src/collider.ts#L56-L94)

## Gameplay [Ben]

(how the gameplay works, animations & game objects)

## the mini-game [Salvatore and Ben]

(how we did the mini-game)

## The music [Ben]

(write about soundbox)

## Render Optimisations [Salvatore]

The biggest problem of raymarching, as stated before, is that it is quite inefficient on current hardware.
It requires a lot of GPU power to render also the simplest scene, and this means that old machines can easily suffer from very low frames per seconds.
This could have affected the playability of the game in old(ish) or cheap(ish) hardware.
We used an Intel integrated GPU on a MacBook pro during development, testing from time to time on other machines with more powerful or slower GPUs and to maintain a playable framerate several tricks were employed.

The easiest one was to use "cone tracing" instead of just sphere tracing, incrementing the epsilon used to detect the surface hit condition with the distance from the camera.
This made the code more complex in several points, including the material detection, but ensured a faster render time.

The biggest improvement, however, was obtained by prerendering the distance from the camera on a smaller texture (256x256) every frame using a larger initial epsilon (the size of the pixel plus another small epsilon).
This allowed to begin the raymarching iteration for a block of pixels from a known shared minimum distance in the main render instead of starting every time from the camera position.

GLSL code was refactored multiple times to keep the framerate between 40 to 60 FPS.

The hardest part to optimize was the real time soft shadows. In the end we could not make any particular useful optimization on that also if Salvatore invested two days in research and experiments.
Poor Salvatore is still not sleeping at night thinking at ways how to optimize soft shadows :) Help him if you can!

All those optimizations have of course a cost in terms of size, but by continuosly iterating between optimizing for code and speed the result was a good compromise between both.

## Code golfing [Salvatore]

<img src="https://github.com/SalvatorePreviti/js13k-2020/blob/screenshots/screenshots/2020-09-19-build-output.jpeg" alt="The build output" width="500px" />

While for our previous game [https://js13kgames.com/entries/xx142-b2exe](xx142-b2.exe) we didn't have to put much energy in [https://en.wikipedia.org/wiki/Code_golf](code golfing), this time much more effort was required.

The biggest portion of the final bundle is occupied by the GLSL code. Our fragment.frag file has 1034 lines!
To reuse functions, uniforms and variables across multiple shaders, the best solution was to have a single big file and switch the main function to use with a string replace when loading. The GLSL transpiler on the browser (ANGLE) already perform unused function elimination and constant folding, so it was not a concern to load unused variables and functions.

- `void main_h()` is the heightmap shader, called only once at startup to render to texture.
- `void main_c()` is the collision shader, called every frame to render to a buffer.
- `void main_p()` is the prerender shader, called every frame to render to texture.
- `void main_m()` is the main shader, called every frame to render to screen.

Since this is a lot of GLSL code, [spglsl](https://github.com/SalvatorePreviti/spglsl), an experimental GLSL minifier written in C++ based on [https://github.com/google/angle](ANGLE) and compiled in WASM for NodeJS, was necessary to stay in the 13k limit. Unfortunately we didn't find any working or very powerful webgl2 (shader version 300 es) minifier around, so I made my own with constant folding, name mangling and basic dead code elimination.

[https://github.com/vitejs/vite](vitejs) was used to have a very fast development environment with hot reload.
With a little of custom code it was also possible to implement a fragment and texture hot reload, to keep the game state valid while refreshing the shaders.

The good thing about ViteJS is that with the same configuration it bundles with rollup when compiling in release mode.
With the addition of terser, babel and eslint (yes, even some eslint autofix rules to make the code smaller) and a lot of custom glue code we had a strong builder and minifier in our hands that even suprassed closure compiler for this specific codebase from our tests.
Terser was also configured to mangle every object property starting with underscore, so we did not have to sacrifice code readability for code size too much.

For zipping, [https://www.npmjs.com/package/adm-zip](adm-zip) monkey patched to use [https://www.npmjs.com/package/zopfli](zopfli) instead of zlib was used to reduce the zip file even more.

Changing a bit the source code of the Soundbox player also helped to save some more bytes in the final build.

It was needed to do several rounds of refactoring to minify the code every few changes, together with the performance optimizations.
