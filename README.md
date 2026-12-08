<p align="center"><img src="docs/banner.png" alt="Tweenery banner" width="100%"></p>

<h1 align="center">Tweenery</h1>

<p align="center"><b>Tweenery Anim: tween, ease and polish keyframe animation right inside Blender.</b><br>
A Blender animation add-on for animators who live in the timeline: tween and blend-to-neighbor sliders, ease curves, F-curve smoothing in the Graph Editor, onion skin ghosting, retiming, a pose clipboard and quick motion paths, all in one sidebar tab.</p>

<p align="center">
<img src="docs/badges/blender.svg" alt="Blender 4.2+">
<img src="docs/badges/platform.svg" alt="Windows x64">
<img src="docs/badges/license.svg" alt="License">
<img src="docs/badges/built-by.svg" alt="Built by Tweenery">
<img src="docs/badges/tween.svg" alt="Tween and ease sliders">
<img src="docs/badges/onion.svg" alt="Onion skin">
</p>

<p align="center"><a href="../../releases/latest"><img src="docs/badges/download.svg" alt="Download" height="56"></a></p>

<p align="center">
<a href="#install-and-create">Install</a> ·
<a href="#what-tweenery-does">What it does</a> ·
<a href="#features">Features</a> ·
<a href="#screenshots">Screenshots</a> ·
<a href="#your-first-polish-pass">First polish pass</a> ·
<a href="#panel-reference">Panel reference</a> ·
<a href="#faq">FAQ</a> ·
<a href="#how-it-works-inside">How it works</a>
</p>

---

## Install and create

1. Download `tweenery.zip` from [Releases](../../releases/latest). Keep it as a ZIP, there is no need to unzip it.
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP, enable **Tweenery**, then open **3D Viewport → N → Tweenery** (the same tab also appears in the **Graph Editor** and **Dope Sheet** sidebars).
4. Select an animated armature or object, go to a frame between two keys and pick a slider such as **Tween** or **Blend to Neighbor** under **Sliders**.
5. Drag the slider (or hold **Alt + 1…6** in the viewport and move the mouse) to create a new inbetween key, then switch on **Onion Skin** to see the frames before and after.

The release bundle targets Windows x64 with Blender 4.2 or later. Tweenery only writes regular keyframes, so every result can be undone with **Ctrl Z** and keeps working in a file opened on a machine without the add-on.

---

## What Tweenery does

Blocking a shot is the fun part. The long part comes after: breakdowns, inbetweens, favouring poses, softening a stiff arc, fixing a foot that pops, stretching a hold by four frames and then cleaning a mocap curve that looks like a seismograph. In stock Blender each of those jobs means a trip into the Graph Editor and a lot of handle dragging.

Tweenery is a Blender animation add-on that gives you animator tools for that whole polish stage:

- **Tween and blend sliders** create breakdowns and inbetweens in one drag: favour the previous or next key, blend toward a neighbour, push or pull a pose, ease in and out.
- **Graph Editor helpers** smooth noisy F-curves, decimate dense keys, clean redundant keyframes and match tangents, so curves stay light and readable.
- **Onion skin ghosting** shows mesh ghosts of past and future frames right in the 3D viewport, coloured and faded by distance.
- **Retiming tools** insert or remove frames, space keys evenly, scale a range and stagger bones for overlapping action.
- **A pose clipboard** copies and pastes poses, pastes them mirrored and keeps eight pose slots per character.
- **Quick motion paths** draw arcs for selected bones around the current frame with one click, so you can check spacing at a glance.

Everything lives in one sidebar tab, so keyframe animation in Blender feels closer to a dedicated animation package without leaving your scene.

### Who it is for

- **Character animators** who block in stepped mode, then need fast breakdowns, inbetweens and spline polish.
- **Game animators** working on cycles, attacks and locomotion, where clean F-curves and exact timing matter.
- **Motion designers** who animate cameras, props and UI elements and want easing and retiming without handle juggling.
- **Mocap cleaners** who smooth and decimate captured data before handing it to a game engine.
- **Students** who want to learn timing and spacing in Blender with immediate visual feedback from onion skins and motion paths.

---

## Features

### Tween and blend sliders
- **Tween** places the current frame between the previous and next keys; 0 is halfway, -100 copies the previous pose, +100 copies the next.
- **Blend to Neighbor** pulls selected channels toward the neighbouring key, perfect for favouring a pose.
- **Push / Pull** exaggerates or relaxes the current pose relative to its neighbours.
- **Ease** shapes an S-curve between two keys for smooth ease in and ease out on a whole range.
- **Blend to Default** returns bones to their rest values gradually, **Blend to Frame** blends toward a pinned reference frame.
- **Blend Offset** moves a whole selected range together so the curve shape is kept.
- Overshoot past ±100 when you need it, 5% snapping with **Ctrl**, and a live percentage readout in the header.
- Works in the 3D Viewport, the Graph Editor and the Dope Sheet, on bones and on objects.

### Graph Editor helpers
- **Smooth** (gaussian) and **Gentle Smooth** for animation curves, with strength and iterations.
- **Low-pass filter** for mocap cleanup that removes jitter but keeps the big motion.
- **Decimate** by ratio or by error threshold, with a live key count before and after.
- **Clean Keys** removes keys that do not change the curve; **Match Slopes** aligns tangents with neighbours.
- **Scale from Neighbor**, **Time Offset** and **Flatten Handles** for quick curve shaping.
- A **Curve Report** box: channels, keys before and after, maximum deviation in frames and values.

### Onion skin and ghosting
- Mesh ghosts of the frames **before** and **after** the current frame, drawn in the 3D viewport.
- Range, frame step or **keyframes only** mode, so blocking poses show up clearly.
- Separate colours for past and future, opacity falloff by distance and **In Front** drawing.
- Per-object or per-collection onion skin, with an automatic refresh when you scrub the timeline.

### Retiming and spacing
- **Insert Frames** and **Remove Frames** at the playhead to push or pull everything after it.
- **Retime Range** scales the selected keys to a new length; **Space Evenly** distributes keys at equal intervals.
- **Stagger** offsets selected bones by a set number of frames for overlapping action and follow-through.
- **Hold** duplicates the current pose a few frames later for a moving hold.
- **Snap to Frames** fixes subframe keys, and **Stepped Preview** toggles ones, twos or threes for a quick blocking check.

### Pose clipboard
- **Copy Pose** and **Paste Pose**, plus **Paste Flipped** that mirrors left and right using standard bone naming.
- **Eight pose slots** per character with thumbnails and names, stored inside the .blend file.
- **Paste Relative** applies the difference between two poses, and **World Space Copy** keeps feet and hands planted.

### Motion paths
- One-click **motion paths** for selected bones, head or tail, in a range around the current frame.
- Frame dots, highlighted keyframes and optional frame numbers to check arcs and spacing.
- **Auto Update** after each edit and quick colour presets per bone group.

---

## Screenshots

**Tween sliders**: a breakdown key created at frame 22 with Tween at -35%, ghosts of the neighbouring keys shown in the viewport.

<p align="center"><img src="docs/01-tween-sliders.png" alt="Tweenery tween and blend to neighbor sliders in Blender" width="100%"></p>

**Graph Editor smoothing**: a noisy mocap curve cleaned with the low-pass filter and decimated from 312 to 46 keys.

<p align="center"><img src="docs/02-graph-editor-smooth.png" alt="Tweenery F-curve smoothing in the Blender Graph Editor" width="100%"></p>

**Onion skin**: three past and three future frames of a jump, coloured and faded by distance.

<p align="center"><img src="docs/03-onion-skin.png" alt="Tweenery onion skin ghosting in Blender" width="100%"></p>

**Retiming in the Dope Sheet**: a hold stretched by four frames and arm bones staggered for overlap.

<p align="center"><img src="docs/04-retime-dope-sheet.png" alt="Tweenery retiming tools in the Blender Dope Sheet" width="100%"></p>

**Pose clipboard**: copy a pose, paste it flipped and keep eight named pose slots per character.

<p align="center"><img src="docs/05-pose-clipboard.png" alt="Tweenery pose clipboard in Blender" width="100%"></p>

**Motion paths**: the hip arc of a jump with frame dots and keyframes highlighted.

<p align="center"><img src="docs/06-motion-paths.png" alt="Tweenery motion paths in Blender" width="100%"></p>

**Preferences**: slider shortcuts, overshoot and onion skin defaults.

<p align="center"><img src="docs/07-preferences.png" alt="Tweenery add-on preferences" width="100%"></p>

---

## Your first polish pass

1. **Block it.** Key your main poses (contact, down, passing, up) on a character rig. Turn on **Stepped Preview → Twos** in the Tweenery tab to judge timing.
2. **Break it down.** Go to a frame between two poses, choose **Tween** and drag toward the pose you want to favour. Repeat for each breakdown.
3. **Check arcs.** Click **Motion Paths → Selected Bones**. Wobbly arcs show up instantly; fix them with **Blend to Neighbor** on the offending frames.
4. **Watch spacing.** Enable **Onion Skin** with **Keyframes only** and a step of 2. Ghosts bunch up where the motion eases and spread out where it is fast.
5. **Retime.** Select the hold, use **Insert Frames** (+4) to let the pose breathe, and **Stagger** the arm chain by 2 frames for overlap.
6. **Spline and clean.** Switch keys to Bezier, open the Graph Editor and run **Gentle Smooth** on the noisy channels, then **Clean Keys** to drop redundant keys.
7. **Save poses.** Store the best key poses in the **Pose Clipboard** slots so you can reuse them in the next shot, flipped if needed.

---

## Panel reference

| Section | Main controls | What they do |
|---|---|---|
| **Sliders** | Tween, Blend to Neighbor, Push / Pull, Ease, Blend to Default, Blend Offset | Create breakdowns and inbetweens on selected bones or objects |
| **Curves** | Smooth, Gentle Smooth, Low-pass, Decimate, Clean Keys, Match Slopes | Clean and simplify F-curves in the Graph Editor |
| **Onion Skin** | Before / After, Step, Keyframes only, Colours, Opacity, In Front | Show ghosts of nearby frames in the 3D viewport |
| **Retime** | Insert / Remove Frames, Retime Range, Space Evenly, Stagger, Hold, Snap | Change timing without touching poses |
| **Pose Clipboard** | Copy, Paste, Paste Flipped, Paste Relative, 8 slots | Reuse and mirror poses across frames and shots |
| **Motion Paths** | Selected Bones, Head / Tail, Range, Frame numbers, Auto Update | Visualise arcs and spacing |
| **Preferences** | Slider shortcuts, overshoot, snapping step, default colours | Tailor the add-on to your workflow |

---

## FAQ

**Does Tweenery change my rig?**
No. It only reads and writes keyframes on the channels you select. Constraints, drivers and bone hierarchies are left alone.

**Will the animation play without the add-on?**
Yes. Every result is a normal Blender keyframe. Onion skins and motion path colours are display only.

**Does it work with objects, not only armatures?**
Yes. Sliders, curve tools and retiming work on any animated object, camera or shape key channel. Pose tools need an armature.

**Can I use the sliders with shortcuts?**
Yes. Hold **Alt + 1…6** in the viewport, Graph Editor or Dope Sheet and move the mouse left or right. Shortcuts can be changed in Preferences.

**Does onion skin slow down playback?**
Ghosts are cached per frame and refreshed only when keys change. On heavy characters use **Keyframes only** or a larger step.

**Can I clean motion capture with it?**
Yes. The low-pass filter and decimate tools are designed for dense mocap curves, with a report of how many keys were removed and the maximum deviation.

---

## How it works inside

- **Key evaluation.** Sliders read the previous and next keyframes of each selected F-curve around the playhead and compute new values in place, then insert regular keys with the same interpolation as their neighbours.
- **Blending maths.** Tween uses linear interpolation between neighbours, Ease uses a sigmoid curve, and Push / Pull scales the offset from the neighbour average, all clamped by the overshoot setting.
- **Curve filters.** Smoothing uses a gaussian kernel over key values; the low-pass mode is a zero-phase filter so timing does not shift. Decimate removes keys whose removal keeps the curve within the error threshold.
- **Onion skin.** The evaluated mesh of each ghost frame is captured once and drawn with the `gpu` module as a translucent overlay, so the scene data is never duplicated.
- **Pose clipboard.** Poses are stored as local transforms per bone in a custom property on the armature, which is why slots travel with the .blend file.

---

## Compatibility and limits

- Blender **4.2 or later**, installed from the ZIP with **Install from Disk**.
- Windows x64.
- Mirror paste expects common left and right suffixes such as `.L` / `.R` or `_l` / `_r`.
- Onion skin works on mesh objects and meshes deformed by armatures; Grease Pencil objects use Blender's own onion skin.
- Very long actions with thousands of keys per channel are supported, but the curve report refreshes more slowly.

---

SEO keywords: blender animation addon, blender inbetween tool, blend to neighbor blender, blender graph editor tools, onion skin blender, blender ghosting addon, smooth fcurves blender, retime animation blender, copy paste pose blender, motion paths blender, blender keyframe tools, blender extension animation
