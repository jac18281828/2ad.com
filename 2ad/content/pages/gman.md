title: GMAN
slug: gman
category: tech
date: 2026-09-06
modified: 2026-12-25
summary: A RenderMan-compatible renderer with a path tracer, a ray tracer and a radiosity pass. Point it at a .rib file, get a picture.

![A room in which a tilted table drops a teal vase, its flowers and water flying, as a small robot on six wheels braces against the table's edge, path-traced by gman]({static}/images/2026/gman-vase-hero.png)

[GMAN](https://github.com/jac18281828/gman) is an open-source, RenderMan-compatible renderer. Point it at a `.rib` file and choose a renderer with `-r`. `gmanzbuffer` is the default preview. `gmanraytracer` adds shadows, reflection and refraction. `gmanpathtracer` adds light bounced off every surface and glossy reflection.

Three posts explain the methods: [What Is Ray Tracing?]({filename}/posts/2026/06.gman-ray-tracer.md), [What Is Radiosity?]({filename}/posts/2026/07.gman-radiosity.md) and [What Is Path Tracing?]({filename}/posts/2026/08.gman-path-tracer.md)

### Get it

Download the build for your machine from the [releases page](https://github.com/jac18281828/gman/releases): Linux x86_64, Linux arm64, macOS arm64 or Windows x86_64. On Linux and macOS, unpack the tarball and install:

```sh
tar xzf gman-X.Y.Z-linux-x86_64.tar.gz
cd gman-X.Y.Z-linux-x86_64
./install.sh
```

`install.sh` installs into `/usr/local`, which may need `sudo`; `--prefix DIR` installs into a directory of your own. The runtime libraries and uninstalling are in the [README](https://github.com/jac18281828/gman#install), and so are the [Windows](https://github.com/jac18281828/gman#windows) steps.

### Ray trace it

From the unpacked folder:

```sh
gman -r gmanraytracer samples/vase.rib
```

That writes `vase.png`, a ray-traced preview of the picture at the top of this page, in a few seconds.

### Path trace it

Add one line to `samples/vase.rib`, under `PixelSamples 2 2`, and render it through the path tracer:

```
Option "pathtracer" "integer samples" [64]
```

```sh
gman -r gmanpathtracer samples/vase.rib
```

Sixty-four paths through each of the four subpixels follow the light as it bounces off the walls, floor and table. The path tracer renders on every core: about 40 seconds on a 64-core machine and one to two minutes on a laptop. The picture at the top traces 512 paths a subpixel, about five minutes on those 64 cores.

### Light it with area lights

`samples/materials.rib` sets four materials before a clay wall and lights them with two area lights, a warm disk overhead and a small blue sphere lamp at the left:

```sh
gman -r gmanpathtracer samples/materials.rib
```

![Four objects before a clay wall, path-traced by gman: a gold ball, a glass ball, a mirror ball and a blue torus, each over a soft shadow]({static}/images/2026/gman-materials.png)

From the left: gold `shinymetal`, `glass`, a `mirror` that takes the wall's clay colour and a `plastic` torus. An area light has size, so each shadow has a soft edge.

### Bounce light under the ray tracer

The ray tracer adds bounce light through a radiosity pass:

```sh
gman --radiosity samples/vase.rib
```

The pass dices the scene into patches and solves the diffuse light bouncing between them by progressive refinement, colour bleeding included. Each surface reflects that light through its own `Kd`. An `ambientlight` stands in for the same light, so dim it or delete it when the pass runs. `Option "radiosity" "float elementsize"` sets the patch size, an eighth of the scene's largest side by default.

### Poke it

A scene is a text file, and one changed line changes the picture. Save this as `first.rib` in the unpacked folder, which holds the tile texture:

```
Display "first.png" "file" "rgba"
Format 640 400 1
Projection "perspective" "fov" [30]
Clipping 0.5 50
Rotate -4 1 0 0
Translate 0 0 8
WorldBegin
LightSource "ambientlight" 1 "intensity" [0.2]
LightSource "distantlight" 2 "from" [-2 2 -3] "to" [0 0 0]
AttributeBegin
Surface "paintedplastic" "Ks" [0] "texturename" ["samples/floor16.tif"]
Color [0.8 0.74 0.63]
Polygon "P" [-8 -1 -8  8 -1 -8  8 -1 8  -8 -1 8]
  "st" [0 0  1 0  1 1  0 1]
AttributeEnd
AttributeBegin
Surface "paintedplastic" "Ks" [0] "texturename" ["samples/floor16.tif"]
Color [0.35 0.55 0.9]
Polygon "P" [-8 -1 5  -8 7 5  8 7 5  8 -1 5]
  "st" [0 0  0 1  1 1  1 0]
AttributeEnd
Surface "plastic"
Color [0.9 0.25 0.2]
Sphere 1 -1 1 360
WorldEnd
```

```sh
gman -r gmanraytracer first.rib
```

Then change one thing at a time and render again. Each picture starts from the file above.

<div class="feature">
<img class="render" src="{static}/images/2026/gman-poke-first.png" alt="a red plastic sphere on a tiled floor before a tiled blue wall">
<div>
<p><strong>The start.</strong> One distant light from the upper left casts a hard shadow on the floor.</p>
</div>
</div>

<div class="feature flip">
<img class="render" src="{static}/images/2026/gman-poke-glass.png" alt="the sphere in glass, the tiles bent and upside down through it">
<div>
<p><strong>Glass.</strong> Make the red sphere's surface <code>Surface "glass"</code>. The sphere acts as a lens and turns the wall and floor upside down.</p>
</div>
</div>

<div class="feature">
<img class="render" src="{static}/images/2026/gman-poke-light.png" alt="the sphere lit from the right, its shadow long across the floor">
<div>
<p><strong>Move the light.</strong> <code>"from" [3 1 -3]</code> swings the light low and to the right. The shadow lengthens to the left and climbs the wall.</p>
</div>
</div>

<div class="feature flip">
<img class="render" src="{static}/images/2026/gman-poke-area.png" alt="the sphere under a disk light, its shadow soft">
<div>
<p><strong>An area light.</strong> Replace the distant light with the disk below, and the shadow goes soft.</p>
</div>
</div>

```
AttributeBegin
  AreaLightSource "arealight" 2 "intensity" [14]
  Translate -1 2.5 -1
  Rotate -90 1 0 0
  Disk 0 1.2 360
AttributeEnd
```

`Option "raytracer" "integer lightsamples" [32]`, above `WorldBegin`, fires 32 shadow rays at the light from each point in place of 4 and clears the grain.

### Scenes made with gman

Three repositories take a scene from RIB to finished picture. Each README shows how to render it.

<div class="feature">
<img class="render" src="{static}/images/2026/gman-still-life.png" alt="a path-traced still life: a gold-leaf ball, a glass ball, a potted cactus, a mirror ball and a blue torus on a marble floor">
<div>
<p><strong><a href="https://github.com/jac18281828/still-life-material">Still life with cactus</a>.</strong> Gold leaf from a custom shader and a glass ball that turns the cactus upside down. <a href="{filename}/posts/2026/10.still-life-with-cactus.md">The post</a> tells how it was made.</p>
</div>
</div>

<div class="feature flip">
<img class="map" src="{static}/images/2026/gman-venus.png" alt="a statue of Venus in a red dress on a plinth, lit from above against black">
<div>
<p><strong><a href="https://github.com/jac18281828/venus">Venus</a>.</strong> The Birth of Venus as a dense triangle mesh, with several shots and a turntable animation.</p>
</div>
</div>

<div class="feature">
<img src="{static}/images/2026/gman-teapot.png" alt="the Utah teapot in a glass museum case">
<div>
<p><strong><a href="https://github.com/jac18281828/teapot">Teapot</a>.</strong> The Utah teapot on display in Mountain View, in a glass case over a lit floor.</p>
</div>
</div>

### What it renders

- **Geometry.** Polygons, the seven quadrics, and bilinear and bicubic patches under every renderer; NURBS patches under the z-buffer. Per-vertex `"N"` shades smoothly, and polygons take their own `"Cs"` and `"Os"`.
- **Surface shaders.** `matte`, `translucent`, `plastic`, `metal`, `shinymetal`, `glass`, `mirror` and `paintedplastic`, which takes texture, opacity and normal maps. `glass` and `mirror` trace rays, so they need the ray tracer or the path tracer.
- **Lights.** `ambientlight`, `distantlight`, `pointlight`, `spotlight` and `domelight`, a uniform sky. `AreaLightSource "arealight"` makes the sphere, disk or polygon after it glow under both tracers.
- **Bounce light.** The path tracer, or the radiosity pass under the ray tracer: `gman --radiosity`, or `Option "render" "string indirect" ["radiosity"]` in the RIB.
- **Denoising.** `Option "pathtracer" "string denoise" ["atrous"]` smooths a path-traced image with an edge-avoiding filter.
- **Antialiasing.** `PixelSamples` through a box, triangle, Gaussian, Catmull-Rom or sinc filter.
- **Textures.** Maps written by `MakeTexture` and `MakeLatLongEnvironment`, at 8 or 16 bits.
- **RIB.** Plain or gzip'd, with `ReadArchive`. An unrecognized request warns once and is skipped.
- **Output.** TIFF at 8 bits, 16 bits or float, PNG and PNM at 8 or 16 bits, and JPEG. OpenEXR is an opt-in beta build option.

### Build from source

Requires CMake 3.24 or newer, a C++20 compiler with `<format>` (GCC 13 or Clang 17 or newer), libtiff, zlib and CLI11 2.4 or newer, which CMake downloads when it finds none installed. libpng and libjpeg are optional: `gman --version` lists the drivers compiled in. On macOS and Linux:

```sh
git clone https://github.com/jac18281828/gman.git
cd gman
cmake --preset dev
cmake --build build --parallel
```

To install into a prefix:

```sh
cmake --install build --prefix /usr/local --strip
```

The installed prefix carries `bin/gman` and a CMake package. A program links gman with `find_package(gman CONFIG REQUIRED)` and `target_link_libraries(app PRIVATE gman::gman)`, and includes `<gman/ri.h>`.

### New to RenderMan?

RenderMan is the interface Pixar published for turning a 3D scene description into an image: cameras, geometry, lights and shaders, all in a plain-text RIB file. It's the API behind decades of film rendering, but the implementations that speak it are proprietary, heavyweight, or both.

### Where to find it

[GitHub](https://github.com/jac18281828/gman), with its [releases](https://github.com/jac18281828/gman/releases) and [changelog](https://github.com/jac18281828/gman/blob/main/CHANGELOG.md), and the original [SourceForge site](https://gman-toolkit.sourceforge.net). Begun in 1999, revived in 2026, licensed LGPL-2.1-or-later.
