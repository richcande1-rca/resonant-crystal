# Resonant Crystal

### The Geometry of Repetition in Motion

An autonomous, continuously evolving three-dimensional fractal sculpture, rendered live in your browser.

> The artwork is not a particular configuration. Its identity resides in the ongoing process of transformation.

Resonant Crystal emerged from an investigation into the Geometry of Repetition (GoR). It is an artistic expression of repetition without exact recurrence, structural continuity without geometric permanence, and the emergence of form through continuous transformation. It is not a mathematical proof or a physical model of crystal growth.

## Experience it

Live: https://richcande1-rca.github.io/resonant-crystal/

Open `index.html` in a WebGL 2-capable browser. The sculpture begins evolving automatically.

- Drag to turn the crystal. When you let go, the camera resumes its own drift from where you left it.
- Tap to strike it: the surface dents and the whole form refolds toward where you touched. Hold a moment longer for a harder strike (Space strikes the centre). Some perturbations fade; some tip part of the crystal into a new state that stays.
- Press ? for a short guide, H for the instrument panel: the eight growth sites, their states, and which taps flipped a site for good.
- Pinch, use the zoom slider, or press + / − to change scale.
- Choose Interactive in the controls to sculpt from stillness: tap, hold, drag and swipe.
- Music starts with your first touch: an ambient pad, with bells that answer each tap. The speaker button or M turns it off.
- Each touch adds energy; keep touching and more happens. The instrument panel shows the level.
- Tap a steady beat and the crystal falls into rhythm with you. Sometimes it answers your touch from the other side.
- First-time visitors get quiet step-by-step prompts, once per visit.
- Press C to toggle controls or F for fullscreen. Adjust resolution if your device struggles to render smoothly.

## Technology

- A single self-contained HTML file
- WebGL 2 and GLSL
- Ray-marched, spatially modulated cubic Julia field, with orbit-trap colouring, soft shadows and a glow aura
- Nebula clouds, light rays, parallax starfield and drifting motes, drawn only where the crystal isn't
- Adaptive detail and resolution: on Auto, shading detail and then pixel count follow the device's frame rate
- Generative Web Audio music; no audio files
- Continuous stochastic geometric drift and coupled local evolution
- Independent color transitions and autonomous camera movement
- Responsive viewport, touch gestures and device-aware rendering resolution
- No external libraries, assets, servers or API keys required

## Version

**v3.0 — Instrument**

The crystal is no longer an object. The screen starts as empty space with a quiet pulse and three wandering lights. Each tap releases a little form from a latent crystal that keeps drifting unseen; a steady rhythm sustains and extends it, an irregular one scatters short-lived fragments, and silence lets everything dissolve back to nothing. Tapping with the pulse grows form faster; tapping against it splits it. The wandering lights join in with growth of their own when they fall into step, and when everything lines up the form blooms. Most v2 controls are gone; settings are resolution, detail and colour. Form exists only while repetition holds it.

**v2.9 — Listening**

The crystal keeps a pulse of its own. Tap with it and it locks in and grows; tap against it and the form fractures and refolds. Three small rhythms live in the branches, each with its own tempo, drifting in and out of step with the pulse; when they line up, the crystal blooms. No tempo stays fixed: every rhythm wanders a little. A strike sends a ripple out through the structure and back, answering warm where the crystal is dense and cool where it is hollow. Left alone for a while, the crystal rests: it slows, quiets and simplifies, then slowly returns on its own.

**v2.5 — Interplay**

The crystal answers back: it echoes strikes from the opposite side, locks onto a steady tapping rhythm and keeps pulsing on the beat, and stiffens where it is touched often. Strikes send shockwaves through the nebula and stars and flare the light rays. The music drives the form: chord changes refold it, bells ripple the surface, and each tap leaves a glow tinted by its note.

**v2.4 — Energy**

Touches build energy that drains slowly: strikes hit harder, evolution and colour speed up, mutation bursts come more often, the glow brightens and the music opens up. Past about half energy the crystal strikes itself. Walk-up prompts now run once per visit.

**v2.3 — Strike**

A touch now strikes the structure: the touched surface dents and springs back, and the fractal's core form parameters get a jolt in the direction of the touch, so the whole crystal refolds and settles into a new shape. Holding strikes harder.

**v2.2 — Adaptive detail**

Three detail levels (Light, Balanced, Full). On Auto the page lowers shading detail before resolution when frames slow, and raises it again when there is headroom. Lighter default on phones and modest GPUs such as Chromebooks.

**v2.1 — Space and sound**

Background nebula, light rays and parallax stars; generative music that answers touch; quiet walk-up prompts; adaptive resolution; half-speed start.

**v2.0 — Touch**

Richer rendering (orbit-trap colour, shadows, occlusion, glow, starfield), finer default detail, drag-to-turn and tap-to-perturb in autonomous mode, a first-run guide and an instrument panel. Interactive sculpting, camera, palette, speed and mutation controls from v1.9 are unchanged.

Earlier: v1.9 (interactive sculpting, bottom dock, artistic controls); v0.8 — Autonomous, the first public release.

Repetition of formation, rather than repetition of form.
