# Baked worlds: walkable, art-directed spaces with offline-quality light

Use this track when the player **walks through a crafted space**: interiors, ruins, buildings, caves, a station, a museum, a hall. Light quality matters more than a moving sun here. The bar is set by the best current browser exploration pieces: path-traced bounce light, colored light shafts, wet reflective floors, a flashlight, and a camera with a lens personality, all built from procedural geometry and synthesized sound. Invent your own place and mood. The techniques transfer; the setting should not.

Every API here was checked against **three r187**. Re-verify against the installed version (see TOOLBOX.md).

## Anatomy of a frontier baked world

The middle column is how a top-tier shipped piece built each layer. The right column is how to build it on this skill's stack.

| Layer | How it was shipped | Build it on this skill's stack |
|---|---|---|
| Renderer | three r185 `WebGLRenderer`, a 16-bit float scene, `antialias:false` | `WebGPURenderer` (WebGL2 fallback), `pass()` HalfFloat targets, TRAA |
| Shading | About 150 uniforms of hand-written GLSL | TSL `Fn`s. If you must embed raw shader code, use `wgslFn`/`glslFn`, never `ShaderMaterial` |
| Bounce light | An **offline C++ path tracer** (768–4096 spp, 5–8 bounces, about 4M vertices per wing) writing a lightmap atlas | `unwrapUVs` → `LightProbeGrid.bake({bounces})` or VXGI → `LightMapper` (dev-time), or an offline bake in Blender Cycles |
| Light for moving things | SH probes (L1/L2) | `LightProbeGrid` added to the scene |
| Glossy reflections | Box-projected probes in an octahedral atlas | `CubeCamera` per room → `pmremTexture` + `getParallaxCorrectNormal` |
| Mirrors | Planar mirror passes for floor and water | `reflector()`, plus `ssr` for everything else |
| Light shafts | Ray-marched volumetrics with shadow maps, colored by stained glass | `VolumeNodeMaterial` (`webgpu_volume_lighting_traa`) + projector `SpotLight.map` |
| Flashlight | A spot shadow with a 4-tap rotated PCF and a beam-profile texture | `SpotLight` + `.map` (beam profile) + shadow, parented to a lagging camera rig |
| Lens | Bodycam: EV exposure, shutter, film grain, chromatic aberration, sharpening, AgX | `film`, `chromaticAberration`, `lensDirt`, `sharpen`, a vignette `Fn`, `AgXToneMapping` |
| HDR display | A separate WebGPU canvas, `rgba16float`, `toneMapping:{mode:'extended'}` | `new WebGPURenderer({ outputType: HalfFloatType })` + `ExtendedSRGBColorSpace` (`webgpu_hdr`) |
| Geometry | **100% procedural JS**: a seeded PRNG and module Web Workers that build `BufferGeometry`. No glTF | The same approach. Kit functions → `BatchedMesh`, built in workers, buffers transferred |
| Textures | About 190 WebP files: albedo `x.webp` and normal `x-n.webp` | KTX2 (UASTC for normals) is preferred. WebP is acceptable |
| Audio | Raw Web Audio, **no audio files**. Synthesized buffers, generated reverb impulse responses (`ConvolverNode`), HRTF `PannerNode`s | The same approach (see the audio section below) |
| Movement | Pointer Lock, WASD, Shift, crouch, analytic box collision. No physics engine | The same approach. Colliders come from the layout data |
| Delivery | A Vite static build, `manualChunks` per wing, lazy-loaded wings, selectable arrival points | The same approach |

What actually earns the "next level" look, in order of impact: **(1) high-sample bounce light**, **(2) shafts + TAA inside a float pipeline**, **(3) parallax-correct and planar reflections on wet surfaces**, **(4) a filmic grade with a camera personality**, and **(5) dense, art-directed procedural geometry**.

## Frame graph

```
scene pass (MRT: output, depth, normal, velocity)  ← lightMap (baked bounce) + LightProbeGrid (moving objects) + PMREM probes
   + reflector() planes (water, wet floor)          + the flashlight SpotLight (shadow + beam map) + key light (shadowed)
 → GTAO for contact detail (the bake already holds large-scale occlusion)
 → volumetric shafts (VolumeNodeMaterial, half resolution) composited before TRAA
 → TRAA (also resolves the volumetric and stochastic noise)
 → exposure (EV) → bloom (subtle) → lens: CA, lensDirt, vignette, sharpen, film grain → AgX
 → canvas (SDR, or HDR with outputType HalfFloatType)
```

## 1. The bake: three routes, same contract

**The contract:** lightmap UVs live in `uv1` with ≥3 texels of padding. The bake stores **irradiance only**: no albedo, no material AO, no exposure. Whatever you bake must stay out of runtime diffuse lighting, or it gets counted twice. Moving objects get the same light from a probe grid.

| Route | When | How |
|---|---|---|
| **A. In-engine (r187)** | Small to medium spaces, fast iteration, WebGPU dev machine | `unwrapUVs` → `LightProbeGrid.bake(renderer, scene, {bounces})` or `VXGIVolume` → `LightMapper`. Canonical: `webgpu_lightmap_baking`. Run it as a **dev tool**, read the texture back, and ship the file. Bake at player runtime only for small rooms, behind the loader. |
| **B. Blender Cycles** | Hero quality without writing a path tracer | Export the procedural geometry (or author it there) → Smart UV / lightmap pack into UV1 → bake **Diffuse, Indirect + Direct, no Color** at 512–4096 samples → denoise (OIDN) → EXR → encode |
| **C. Custom path tracer** | You need full control: millions of vertices, spectral glass, contact-occlusion fields | C++ (Embree) or a GPU tracer reading the same layout data. Output: an irradiance atlas, an octahedral specular atlas, and volume fields |

**Encoding:** 8-bit WebP and PNG clip HDR. Store irradiance as RGBM, a log encoding, or KTX2 UASTC-HDR, or as a half-float `.bin.gz` for volume fields. Decode in a TSL `Fn` before assigning to `lightMap`.

**The bake manifest is mandatory.** Write `lighting/data.json` next to the outputs:

```json
{ "signature": "<hash of layout params + geometry version>", "samples": 2048, "bounces": 7,
  "width": 2048, "height": 1094, "files": { "indirect.webp": "<sha256>", "probes.bin.gz": "<sha256>" } }
```

At runtime, compare the manifest's `signature` with the current layout. On a mismatch, **fall back to live lights** (key light + probe grid + `ssgi`) and log it. Never apply a stale lightmap to changed geometry: it smears light across the wrong surfaces.

```js
import { unwrapUVs } from 'three/addons/utils/unwrapUVs.js';
import { LightProbeGrid } from 'three/addons/lighting/LightProbeGrid.js';
import { LightMapper } from 'three/addons/lighting/LightMapper.js';
import { lightProbeGridIrradiance } from 'three/addons/tsl/lighting/LightProbeGridNode.js';

// DEV-TIME BAKE (route A). WebGPU only. ≤256 samples (half-float accumulation).
const atlas = unwrapUVs( staticRoot, { resolution: 2048, padding: 3 } ); // writes uv1
const probes = new LightProbeGrid( size.x, size.y, size.z, 12, 6, 24 );
probes.position.copy( center ); probes.updateBoundingBox();
probes.bake( renderer, scene, { cubemapSize: 32, near: 0.05, far: 60, bounces: 3 } );

const mapper = new LightMapper( renderer, atlas.resolution, ( p, n ) => lightProbeGridIrradiance( probes, p, n ), { lights: [ keyLight ] } );
mapper.addObjects( staticMeshes );
mapper.update( 64 );                       // or update() once per frame for a progressive bake
for ( const m of staticMaterials ) m.lightMap = mapper.texture;
scene.add( probes );                       // the same grid lights moving objects at runtime
// export: read mapper.texture back (readRenderTargetPixelsAsync), encode, write file + manifest
```

## 2. Light for moving objects and glossy reflections

- **Diffuse on moving objects:** add the baked `LightProbeGrid` to the scene (see `webgpu_lightprobes`). Props, the player's hands, and debris then sit in the same bounce light as the walls.
- **Glossy, per room:** one `CubeCamera` per room, rendered once after the lightmap is applied. Then sample it parallax-corrected so reflections line up with the walls:

```js
import { Fn, pmremTexture, reflectVector, getParallaxCorrectNormal, uniform } from 'three/tsl';

const roomSize = uniform( new THREE.Vector3( 20, 9, 35 ) ), roomCenter = uniform( new THREE.Vector3( -4.5, 4.5, 0 ) );
const roomSpecular = Fn( ( [ roughness ] ) => {
	const dir = getParallaxCorrectNormal( reflectVector, roomSize, roomCenter );
	return pmremTexture( roomCubeRT.texture, dir, roughness );
} );
tileMaterial.envNode = roomSpecular( tileMaterial.roughnessNode ?? 0.3 );
```

Blend between the two nearest rooms' probes with `smoothstep` across doorways: sample probe `i` and probe `i+1` and mix them.

## 3. Water, wet floors, and mirrors

- **Planar water / floor:** `const r = reflector( { resolutionScale: 0.5 } ); r.target.rotateX( -Math.PI/2 ); scene.add( r.target );` then `material.emissiveNode = r.mul( fresnel )`. Distort `r.uvNode` with the ripple normal (see `webgpu_reflection`).
- **Ripples that react:** a compute heightfield (`webgpu_compute_water`) gets impulses from footsteps, drips, and falling debris. Feed its normal into both the reflector UV offset and the refraction.
- **Everything else:** `ssr` + denoise for glossy tiles and metal.
- **Wet and dry:** a puddle mask (noise × baked AO × floor height) drives roughness 0.05↔0.6 and darkens the albedo.

## 4. Light shafts, stained glass, and dust

- The shafts are a `VolumeNodeMaterial` box over each sunlit hall, at half resolution, resolved by TRAA (`webgpu_volume_lighting_traa`). They need a **shadowed** key light: dust in the shadows is what makes a shaft read.
- **Stained glass:** a `SpotLight` with `.map = glassTexture` (a projector light, `webgpu_lights_projector`) tints both the floor and the volume.
- **Dust motes:** GPU-compute sprites (PATTERNS §5) that are brighter inside the shaft (sample the same light/shadow term).

## 5. The flashlight and the camera rig

```js
const torch = new THREE.SpotLight( 0xfff1dc, 0, 26, THREE.MathUtils.degToRad( 24 ), 0.55, 2 );
torch.map = beamProfileTexture;        // hot core + falloff rings, like a real reflector
torch.castShadow = true; torch.shadow.mapSize.setScalar( tier.shadowMap ); torch.shadow.normalBias = 0.02;
rig.add( torch, torch.target ); torch.target.position.set( 0, 0, -1 );
// each frame: the torch slerps toward camera.quaternion with ~80 ms lag; intensity ramps on toggle (F)
```

Bodycam feel comes from the head-bob amplitude being proportional to speed, a crouch lerp, a slight roll on strafe, and the torch lagging the view. Put a **"Body movement" slider** in the settings, because motion sickness is real.

## 6. Lens and grade

```js
import { film } from 'three/addons/tsl/display/FilmNode.js';
import { chromaticAberration } from 'three/addons/tsl/display/ChromaticAberrationNode.js';
import { lensDirt } from 'three/addons/tsl/display/lensDirt.js';
import { sharpen } from 'three/addons/tsl/display/SharpenNode.js';

const ev = uniform( 0 ); // exposure slider, in stops
let img = resolved.mul( pow( 2, ev ) );                       // after TRAA
img = img.add( bloom( img, 0.15, 0.5, 1.2 ) );
img = lensDirt( img, dirtTexture, 0.4 );
img = chromaticAberration( img, bodycam.mul( 0.6 ) );
img = img.mul( vignette( screenUV, bodycam ) );               // your Fn: smoothstep on radial distance
img = film( sharpen( img, sharpness ), grainIntensity );     // grain last, so it isn't sharpened
renderPipeline.outputNode = img;                              // renderer.toneMapping = AgXToneMapping
```

Settings to expose: Exposure (EV), Lens strength (0–1), Body movement, Sharpness, Quality tier, Bounced light, Light shafts, Reflections, Sound, and HDR output.

**HDR output:** `new WebGPURenderer({ outputType: THREE.HalfFloatType })`, `ColorManagement.define({[ExtendedSRGBColorSpace]: ExtendedSRGBColorSpaceImpl})`, and `renderer.outputColorSpace = ExtendedSRGBColorSpace` (see `webgpu_hdr`). Gate it on `matchMedia('(dynamic-range: high)')` and a WebGPU backend, and show a toggle.

## 7. Procedural architecture

- **The layout is data.** Rooms are records (`{ id, bounds, floorY, openings[], materials, props[] }`) created by a seeded PRNG (mulberry32). That same data produces the geometry, the colliders, the audio rooms, the probe volumes, and the **bake signature**.
- **Kit functions, not models:** a wall with openings, tiled floors with grout and missing tiles, columns, stairs, railings, ladders, louvres, and debris scatter. Merge per material into a `BatchedMesh` (static) or an `InstancedMesh` (repeated props).
- **Build off the main thread:** `new Worker(new URL('./wing.worker.ts', import.meta.url), { type: 'module' })`. The worker returns typed arrays (position, normal, uv, uv1, index) as **transferables**, and the main thread wraps them in `BufferGeometry`.
- **Wear is what makes a space feel lived-in:** vertex-color grime gradients near the floor, leak streaks under openings, chipped edges by noise, and litter decals. Variation should come from noise and the PRNG, never from one tiling texture.

## 8. First-person controller and collision

- Pointer Lock (`requestPointerLock` on click, pause on `pointerlockchange`), WASD and arrows, Shift to hurry, C to crouch. Touch gets a virtual stick plus drag-to-look.
- **Analytic collision from the layout:** treat the player as a capsule (or circle in XZ plus a height), and walls as 2D segments/AABBs per room. Resolve by pushing out along the normals, with two iterations. Stairs and ramps are height functions per room. Fall into basins only where the layout marks them. This is cheaper and more robust than a physics engine for walking.
- Add region triggers (enter a room → crossfade the audio room, change the probe blend, toast the room name) and arrival points (a `<select>` of named rooms).

## 9. Audio: fully synthesized Web Audio

```js
const ctx = new AudioContext( { latencyHint: 'interactive' } );   // resume() on the first gesture
const master = ctx.createGain(); master.connect( ctx.destination );

function roomIR( seconds, decay, brightness ) {                    // generated reverb impulse, no files
	const len = Math.ceil( ctx.sampleRate * seconds ), ir = ctx.createBuffer( 2, len, ctx.sampleRate );
	for ( let c = 0; c < 2; c++ ) { const d = ir.getChannelData( c ); let lp = 0;
		for ( let i = 0; i < len; i++ ) { const t = i / len; lp += ( Math.random() * 2 - 1 - lp ) * brightness * ( 1 - t );
			d[ i ] = lp * Math.pow( 1 - t, decay ); } }
	return ir;
}
// per room: ConvolverNode (normalize=false) with roomIR(RT60 from the room's volume and materials), crossfaded on entry
// beds: looped noise buffers → BiquadFilter (rain, wind, distant traffic, running water); drips and footsteps are short synthesized one-shots
// positional one-shots: PannerNode { panningModel: 'HRTF' } (or THREE.PositionalAudio), max ~5 at once, StereoPanner fallback
```

Footsteps pick their timbre from the floor material in the layout (tile, metal grate, water depth). A tiled hall should sound like one.

## 10. Loading, chunks, and tiers

- **Vite** `build.rollupOptions.output.manualChunks`: `three`, then one chunk per region (`hall`, `annex`, …) plus shared systems (`acoustics`). Lazy-`import()` a wing when the player approaches it or picks it as their arrival point.
- **Loader:** progress bar → fetch the bake manifest → load textures → build the geometry in workers → `await renderer.compileAsync(scene, camera)` → "Explore" button (which also unlocks audio).
- **Tiers:** Performance / Balanced / Native / Ultra change the pixel ratio, shadow map size, volumetric steps, `ssr` on/off, the reflector `resolutionScale`, and grain. A **conservative mode** for mobile and weak GPUs uses a lower-resolution bake, no shafts, and no SSR.
- **Stills:** a "Save still" action renders one frame without the HUD and calls `canvas.toBlob('image/jpeg')`.

## Checklist before shipping

- [ ] The bake manifest's signature matches the layout, with a live-light fallback tested
- [ ] Moving objects lit by the probe grid, not a flat ambient
- [ ] At least one reflective plane (water or wet floor) with ripple distortion
- [ ] Shafts visible against shadow, with dust motes inside them
- [ ] Exposure, lens, motion, and quality settings, plus a pause menu
- [ ] Synthesized ambience + room reverb + HRTF one-shots, unlocked on the first gesture
- [ ] No hitch on the first frame (`compileAsync`), and wings lazy-loaded
- [ ] HDR output toggle when available, and SDR tone-mapped otherwise
