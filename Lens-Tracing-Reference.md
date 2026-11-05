What the [tutorial](Lens-Tracing-Tutorial) leaves out: every camera setting, the console variables, the limits, and what is coming next.

- [Every camera setting](#every-camera-setting)
- [Console variables](#console-variables) and debug views
- [Experimental features](#experimental-features)
- [See-through objects](#see-through-objects)
- [Performance](#performance)
- [Requirements](#requirements)
- [Technical limits](#technical-limits)
- [Roadmap](#roadmap)
- [More troubleshooting](#more-troubleshooting)
- [Need help?](#need-help)

## Every camera setting

The **Lens Tracing** section of the camera's Details, from top to bottom:

- It has six groups, each with its everyday settings first.
- **Focus** keeps its debug display in a **Debug** group, and **Exposure** its rarer settings in an **Advanced** one. Both stay closed until you open them, and the editor remembers.
- **Sensor** holds a **Filmback** group, with Recommended Sensor and the sensor size, and a **Noise** group with its own Advanced.
- Rows marked *Cine Camera* or *Post Process* are those components' own settings, moved into the section. Sequencer and Blueprints see the same properties.
- A row marked "Keyframeable" keys in Sequencer.

| Group | Setting | What it does |
| --- | --- | --- |
| Lens | Lens Data | The lenses this camera can mount. A new camera has **Standard_50mm**. |
| | Active Lens | Index of the mounted lens. Keyframeable. Out of range: an ordinary, untraced Cine Camera. |
| Iris | Bladed Iris | Ticked (default): polygonal bokeh as the iris closes. Off: a round iris at every f-stop; Blade Rotation greys out. |
| | Diaphragm Blade Count (*Cine Camera*) | Iris blades, 4 to 16. Past the lens's widest stop the bokeh becomes a rounded polygon, straighter as the iris closes. See *Blades and focus methods* below. |
| | Blade Rotation | Turns the iris, in degrees; positive values turn the bokeh counterclockwise. 0: a flat blade edge at the bottom of background bokeh. Keyframeable. |
| Focus (*Cine Camera*) | Focus Method, Manual Focus Distance (eyedropper) | The plane in focus. With no focus distance, the sensor stays at the lens's last Thickness: infinity for the included lenses. |
| | Zoom Focal Length | Zoom lenses only; the row shows while one is mounted. The focal length the zoom is set to, as marked on the lens, kept within its range. Keyframeable. Default 35 mm. |
| | *Debug:* Draw Debug Focus Plane, Debug Focus Plane Color | Shows the plane in focus in the viewport. |
| Exposure | Metering Mode (*Post Process*) | Unreal's exposure method. Manual makes ISO, aperture and shutter speed set the brightness. A new lens tracing camera has it ticked, on Auto Exposure Histogram. |
| | Auto ISO | Ticked (default): with an automatic Metering Mode, the camera picks the ISO the brightness needs and shows it next to the box. The sensor noise uses that ISO. Off, or with Manual metering: the ISO below. |
| | ISO | Unreal's exposure in Manual metering, and the sensor's read noise. Greyed while Auto ISO picks the ISO. Keyframeable. Default 100. |
| | Current Aperture (*Cine Camera*) | The f-stop. It stops at the lens's widest stop; on a zoom, at the widest stop of the current zoom setting. Keyframeable. |
| | Shutter Speed (1/s) | Exposure time 1/Shutter Speed: Unreal's exposure, the sensor noise and the plugin's motion blur. Keyframeable. Default 60. |
| | *Advanced:* Exposure Method (*Cine Camera*) | Enabled (default): the camera writes its aperture, shutter speed and ISO into the view. Do Not Override: Post Process Volumes keep them. |
| | *Advanced:* Exposure Compensation (*Post Process*) | Exposure offset in stops. A new lens tracing camera has it ticked at 0: a neutral exposure, where Unreal's default adds one stop. |
| | *Advanced:* Min EV100, Max EV100 (*Post Process*) | The range of scene brightness Unreal's automatic exposure follows. Auto ISO stops at the matching ISO. |
| | *Advanced:* Speed Up, Speed Down (*Post Process*) | How fast Unreal's automatic exposure follows the scene. |
| Sensor | Filmback (*Cine Camera*) | The sensor size. A sensor larger than the image circle shows its dark edge. |
| | *Filmback:* Recommended Sensor | Ticked: the filmback follows the mounted lens and takes the largest preset its image circle covers; for a zoom, over its whole range. The preset and the sensor size grey out. Off by default. |
| | *Noise:* Sensor Noise | Ticked: the sensor's noise. Off by default. |
| | *Noise:* Base ISO | The sensor's native sensitivity: the ISO at which its photosites fill up. Greyed while Sensor Noise is off. |
| | *Noise > Advanced:* Pixel Pitch, Full Well Capacity, Read Noise, Read Noise High ISO, Dark Current, Gain Variation, Color Filter Array, Daylight White Balance | The rest of the sensor. The defaults are a full-frame CMOS sensor of about 24 megapixels. Greyed while Sensor Noise is off. |
| Lens Effects | Focus Breathing | On (default): the field of view follows focus, as on a lens that moves as a whole to focus. Off: fixed at the effective focal length. |
| | Distortion | The lens's real distortion. The camera renders the extra margin it needs and crops it. |
| | Mechanical Vignetting | Glass edges cut the light off axis: cat's eyes and dark corners. |
| | Natural Vignetting | Light reaches the corners of the sensor at a slant, so they darken gently, as with every lens (the cos⁴ law). Off: even illumination. |
| | Field Curvature | Off-axis focus on the lens's curved field: the Petzval swirl. Needs Distortion. |

Notes on the table:

- **Blades and focus methods.** Diaphragm Blade Count is used with Focus Method Manual (the default) or Tracking. With the other methods, the post process settings give the blades and the round-iris f-stop: **Number of diaphragm blades** and **Maximum Aperture (min F-stop)**. The blades change the shape only: the bokeh keeps the f-stop's brightness.
- **Tracking focus.** The tracked actor is in **Current Camera Settings > Focus Settings**, with Smooth Focus Changes, Focus Smoothing Interp Speed and Focus Offset.
- **Set from the lens**, in **Current Camera Settings > Lens Settings**: Min FStop (the lens's widest stop, where the iris is round), the focal length range (one focal length for a prime) and Squeeze Factor (1).
- **Current Focal Length** is locked, because the lens sets it. With Focus Breathing it shows the framing focal length at the current focus.
- **Hidden rows.** The motion blur's settings and the Chromatic Aberration switch are hidden while those effects are experimental: see [Experimental features](#experimental-features).
- **Which camera.** The plugin uses the view target's first active camera component, as the engine does.
- **Older levels.** Cameras saved before the camera had its own Shutter Speed and ISO keep their Post Process values: they move to the camera when the level loads.

## Console variables

Type them in the console, or set them in `DefaultEngine.ini` under `[SystemSettings]`.

Five lens effects also have a switch on each camera: Distortion, FieldCurvature, Rims, Blades and NaturalVignetting. At 0 the variable turns the effect off for every camera; at 1 each camera decides.

| Variable | Default | What it controls |
| --- | --- | --- |
| `r.LensTracer` | 1 | The whole plugin. 0: engine depth of field as usual. |
| `r.LensTracer.SampleDensity` | 1.0 | Rays per pixel of blur area, capped by the lens's Max Rays Per Pixel. |
| `r.LensTracer.Pyramid` | 1 | Large blurs gathered at lower resolution: faster and cleaner. 0: full resolution only. |
| `r.LensTracer.TemporalDepth` | 1 | Steadies the depth at the edges of objects, which Unreal's anti-aliasing (TSR or TAA) shakes from frame to frame. 0: bright edges may flicker. |
| `r.LensTracer.Distortion` | 1 | Lens distortion, with automatic overscan and crop, where the camera's Distortion is ticked. 0: undistorted image everywhere. |
| `r.LensTracer.FieldCurvature` | 1 | Off-axis focus follows the curved field and astigmatism, where the camera's Field Curvature is ticked. 0: one flat focus plane everywhere. Needs the distortion. |
| `r.LensTracer.Rims` | 1 | Glass edges cut the light off axis (cat's eyes and vignetting), where the camera's Mechanical Vignetting is ticked. 0: only the iris limits rays, everywhere. |
| `r.LensTracer.Blades` | 1 | Iris blades from Diaphragm Blade Count, round at the lens's widest stop, where the camera's Bladed Iris is ticked. 0: always round. |
| `r.LensTracer.NaturalVignetting` | 1 | The gentle darkening toward the corners, where the camera's Natural Vignetting is ticked. 0: even illumination everywhere. |
| `r.LensTracer.ChromaticAberration` | 0 | 1: colour fringes, on every camera. See [Experimental features](#experimental-features). |
| `r.LensTracer.MotionBlur` | 0 | 1: the plugin's own motion blur. 2: Unreal's motion blur instead; part of the image can turn black. See [Experimental features](#experimental-features). |
| `r.LensTracer.SensorNoise` | 1 | 1: sensor noise on the cameras whose Sensor Noise is ticked. 0: never. 2: also on views traced through the default lens. |
| `r.LensTracer.AutoISO` | 1 | 1: Auto ISO where the camera's Auto ISO is ticked. 0: the noise always uses the ISO set. |
| `r.LensTracer.DefaultLens` | 0 | 1: trace every perspective view without a lens tracing camera through Zoom_24_48mm, at 24 mm. A debug aid; a packaged game traces only if that lens is cooked with it. |
| `r.LensTracer.Debug` | 0 | Debug views, below. |

**Debug views** (`r.LensTracer.Debug`):

| Value | What it shows |
| --- | --- |
| 1 | Red: blur radius (1.0 = 10 pixels). Green: rays used / Max Rays Per Pixel. Blue: resolution level of large blurs. |
| 2 | Sensor. Green: distance from centre / image-circle radius. Blue: glass edges cut the aperture. Red: outside the image circle. |
| 3 | Share of the aperture the glass edges let through. White: all of it. |
| 4 | Pixels split across a silhouette. Red: near side. Green: far side. Black: one depth. |
| 5 | Sensor noise: signal-to-noise ratio per channel, brighter is cleaner (white: 255 and more). The lens renders normally. Use Manual metering. |
| 6 | Shutter, with `r.LensTracer.MotionBlur 1`. Red: motion during the exposure (1.0 = 20 pixels). Green: rays used / Max Rays Per Pixel. Blue: rolling-shutter shift (1.0 = 20 pixels). |
| 7 | Camera moves, with `r.LensTracer.MotionBlur 1`. Red: part of the pixel blurred with the camera's move as a whole. Green: part traced ray by ray. Blue: where the camera's move differs between neighbouring pixels. |
| 8 | Chromatic aberration, with `r.LensTracer.ChromaticAberration 1`. Red: how far apart the red and blue images are (1.0 = 5 pixels). Green: rays used / Max Rays Per Pixel. Blue: how much the blur differs between the colours (1.0 = 5 pixels). |

Views 1 to 3 are also in the Lens Editor's preview (Blur radius, Image circle, Vignetting), without the console.

## Experimental features

Colour fringes and the plugin's own motion blur work, but they are still being optimized. Both are off by default and their camera rows are hidden. One console variable turns each on, for every camera at once.

| | Colour fringes (chromatic aberration) | Motion blur |
| --- | --- | --- |
| Turn on | `r.LensTracer.ChromaticAberration 1` | `r.LensTracer.MotionBlur 1` |
| What you get | Purple and green fringes on blurred edges and highlights, and colour edges toward the corners, from the lens's Abbe Numbers. Focus is set for green. | Blur from Shutter Speed, with the camera's rolling shutter. Out-of-focus lights streak with their bokeh shape. |
| Where it shows | Every camera, and the Lens Editor's preview | Play and Game View (**G**), in a Realtime viewport with the game not paused |
| Cost | The lens renders about 2.5 times slower: each colour is followed on its own | About 1.3 ms at 1920 × 1080 for a moving camera, more where close objects cross the view. Moving objects cost about one ray per pixel of their streaks |
| Limits | No anomalous glass (fluorite, ED) | It can't see what is behind a moving object, which keeps hard edges and a faint trail. Camera moves blur correctly |
| Not validated yet | Movie Render Queue | Movie Render Queue, and scrubbing Sequencer |

Unreal's own motion blur is off on the lens tracing camera. `r.LensTracer.MotionBlur 2` brings it back in place of the plugin's, but part of the image can turn black.

## See-through objects

The lens reads the opaque depth buffer, so a window at 1.5 m in front of a wall at 30 m is blurred as if it were at 30 m. Two workarounds:

1. **Material writes depth.** Enable **Output Depth and Velocity** on the translucent material. Catch: it can no longer read Scene Depth (Depth Fade and Scene Depth refraction setups fail to compile), and what is seen through it takes its depth.
2. **Depth proxy.** Duplicate the mesh with an invisible material: Additive, Unlit, Emissive 0, Opacity 1, Output Depth and Velocity on. The real material stays unchanged.

## Performance

Cost grows with output resolution and rays per pixel; sharp areas are cheap. On an RTX 3090 with 64 rays per pixel:

| Output | In focus | Blurred |
| --- | --- | --- |
| 1920 × 1080 | about 0.7 ms | about 1.8 ms |
| 3840 × 2160 | — | about 7.2 ms |

| Extra | Cost at 1920 × 1080 |
| --- | --- |
| Iris blades, at f/4 | about 0.35 ms |
| Sensor noise | about 0.05 ms |
| Colour fringes, motion blur | See [Experimental features](#experimental-features) |

For previews, lower `r.LensTracer.SampleDensity` or the lens's Max Rays Per Pixel (64 or 128). Keep `r.LensTracer.Pyramid 1`.

## Requirements

| Requirement | Value |
| --- | --- |
| Engine | Unreal Engine 5.8 |
| Shader model | Shader Model 6 (SM6), which needs DirectX 12. Below it, for example with DirectX 11, the camera renders as a plain Cine Camera and the Output Log warns once |
| Tested platform | Windows, DirectX 12: the editor, Movie Render Queue and packaged games (Development) |
| Anti-aliasing | TSR or TAA recommended; the lens pass runs after them |
| Engine plugins used | Cinematic Camera (built in) |

- Without its `Binaries` folder, the plugin compiles on first launch, which needs a C++ project.
- No project setting is needed. The plugin registers its shaders at startup, so it must be enabled when the editor launches.
- Only views seen through a lens tracing camera are traced. Engine depth of field and motion blur are turned off on those views only: the plugin makes its own depth of field.
- Lens lengths are in millimetres. Focus distances are in scene units, converted with the world's World to Meters.

## Technical limits

- Spherical, centred surfaces only: no aspheres, no anamorphic squeeze.
- Focusing moves the whole lens (the sensor), zooms included: no internal focusing. Between the positions a zoom lists, its moving gaps change in straight lines.
- Colours split from each glass's refractive index and Abbe number only: no anomalous glass (fluorite, ED). The Lens Editor's drawing keeps a round iris.
- At most 32 glass edges and 1024 rays per pixel.
- Orthographic views are never traced.
- Silhouettes over strong blur can show a mixed-colour halo: the background is not hidden behind them.
- Motion blur treats motion as a straight line during the exposure, and a small moving light gains up to a third of its energy. Its other limits are in [Experimental features](#experimental-features).
- Sensor noise: no hot pixels, row noise or Bayer colour pattern yet.
- Movie Render Queue: render at the sensor's aspect ratio, and set an overscan override with High Resolution tiles, as the tutorial's [Shooting a sequence](Lens-Tracing-Tutorial#part-6-shooting-a-sequence) says. The included lenses need at most 6 % of overscan. Temporal samples mix both lenses on an Active Lens change and average the sensor noise; they don't add rays.
- Not validated yet: Movie Render Queue graph configs, Shipping builds and platforms other than Windows.

## Roadmap

What is planned. There are no dates, and the order can change: tell us what matters most for your shots (see *Need help?*).

**Being finished**

| Coming | What you get |
| --- | --- |
| Motion blur out of experimental | The plugin's own motion blur, made faster where moving objects cross depth edges, then shown on the camera again. |
| Faster chromatic aberration | Colour fringes at less than today's 2.5 times the cost, then a switch on the camera again. |

**Closer to a real camera**

| Coming | What you get |
| --- | --- |
| Special glass | Fluorite and ED elements keep their own colour behaviour: Tele_300mm loses the slight colour fringes it shows today. |
| T-stops | Light lost in the glass and at each surface: the exposure follows the lens's T-stop, as on cine lenses. |
| Aspherical surfaces | Imported lenses keep their aspheres, so their distortion and sharpness match the real lens. |
| Internal focusing | Lenses that focus with an inner group or floating elements breathe and focus close like the real ones. |
| Zoom viewpoint | The viewpoint drifts a few millimetres as you zoom, as on a real zoom. |
| See-through objects in focus | Glass, water and smoke focus at their own distance, with no material setting. |
| Sensor flaws | The colour blotches of a Bayer sensor in low light, hot pixels and row noise. |

**New looks**

| Coming | What you get |
| --- | --- |
| Flares and ghosts | Ghosts traced from the lens's own surfaces, coloured by their coatings; a starburst from the iris blades. |
| Anamorphic lenses | Oval bokeh and the horizontal squeeze. |
| Tilt-shift | Tilted and shifted elements: a tilted plane of focus. |
| Soap-bubble bokeh | The bright-rimmed bokeh of over-corrected lenses, and the smooth or harsh backgrounds that spherical aberration gives. |
| Diffraction | The softening of small apertures, as when you stop down to f/16 and beyond. |
| Aperture and shutter priority | The camera sets the shutter speed, or the f-stop, from the meter, as on your camera. |
| Film look | Halation and film grain. |
| Fisheye lenses | Fisheyes wider than about 120°. |
| Smoother colour fringes | One wavelength per ray instead of three colour bands. |

**More accuracy and speed**

| Coming | What you get |
| --- | --- |
| Third-order optics | Spherical aberration and coma, and cat's eyes that stay exact at the corners of wide angles. |
| Cleaner edges | No halo around a sharp object in front of a very soft background, and a blurred or moving foreground that lets the background show through its edges. |
| Reference mode | An exact ray-by-ray render, to compare a shot against the truth. |
| Faster large bokeh | A gather pass and bokeh sprites for strong blur, and smoother large bokeh. |

## More troubleshooting

The tutorial's [Quick answers](Lens-Tracing-Tutorial#quick-answers) cover the common cases. The rarer ones:

| Problem | Fix |
| --- | --- |
| A black band over part of the image | Unreal's own motion blur is on (`r.LensTracer.MotionBlur 2`). Type `r.LensTracer.MotionBlur 0`, the default, or 1 for the plugin's own. |
| No motion blur | It is experimental and off by default: type `r.LensTracer.MotionBlur 1`, then Play or press **G** in the viewport. The viewport must be Realtime and the game not paused. **Amount** and **Max**, in the camera's **Post Process > Rendering Features > Motion Blur**, must be above 0. |
| No colour fringes | They are experimental and off by default: type `r.LensTracer.ChromaticAberration 1`. The lens needs Abbe Numbers too. **Post Process > Lens > Chromatic Aberration** is Unreal's screen effect, not the lens's. |
| A moving object keeps hard edges and a faint trail | A known limit of the motion blur: it can't see what is behind a moving object. Camera moves blur correctly. |
| Edges of bright objects flicker | Type `r.LensTracer.TemporalDepth 1`. |
| Smeared columns at the sides of a Movie Render Queue frame, or frames larger than the output | Render at the sensor's aspect ratio. With High Resolution tiles, set **Camera > Overscan Percentage Override** to 10 %. See the tutorial's [Shooting a sequence](Lens-Tracing-Tutorial#part-6-shooting-a-sequence). |

Still stuck? Open **Window > Output Log** and search for `LensTracer`. Its warnings say what is wrong with a lens.

## Need help?

Contact: [contact@universaltoolcompiler.org](mailto:contact@universaltoolcompiler.org).

Please send:

- Your Unreal version and graphics card.
- A screenshot of the problem.
- The lines containing `LensTracer` from the Output Log.
- Which lens you used, and any console commands you changed.
