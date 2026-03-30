# Orb Portal Scroll Experience — Implementation Spec

> **Purpose**: Copy-paste-ready instructions for Claude Code to implement the full orb-emerges-from-ocean → zoom → particle-disperse → portal-reveal scroll sequence.
>
> **File**: `index.html` (single file, all inline)
>
> **Dependencies already loaded**: Three.js (importmap), GSAP + ScrollTrigger + ScrollToPlugin + SplitText (CDN)

---

## THE VISION (5 scroll beats)

```
BEAT 1 — EMERGE (0–20% of pinned scroll)
  The orb rises through the ocean surface. User sees it crest the waterline —
  a glowing particle sphere breaking through Gerstner waves. Slow, weighty, gravitational.

BEAT 2 — APPROACH (20–45%)
  The orb glides toward the camera, growing larger. It crosses the midground
  and arrives at a commanding foreground size. Hero text fades out. Momentum builds.

BEAT 3 — DISPERSE (45–65%)
  The orb EXPLODES outward — particles scatter along their individual directions
  while the sphere simultaneously expands. The effect is a starburst/supernova
  that feels alive and chaotic, not a uniform scale-up.

BEAT 4 — PORTAL ENGULF (65–90%)
  The void sphere (dark interior) continues expanding and overtakes the scattered
  particles. It grows to fill the entire viewport. The user is swallowed into
  darkness — the dark blue (#060f1a) that IS the next section's background.

BEAT 5 — REVEAL (90–100%)
  The next section content fades up from within the darkness. The portal has
  become the background. Seamless transition — no visible cut.
```

---

## CHANGE 1: Add `uScatter` uniform to orb shader

### What to change

In the orb `ShaderMaterial` uniforms (around line 1248), add a new uniform:

```js
uniforms: {
  uTime:       { value: 0.0 },
  uBrightness: { value: 0.0 },
  uOrbScale:   { value: 1.0 },
  uScatter:    { value: 0.0 },        // ← ADD THIS (0 = sphere, 1 = fully scattered)
  uPixelRatio: { value: renderer.getPixelRatio() },
  uDayNight:   { value: 0.0 },
},
```

### Update the vertex shader (replace the entire vertex shader string)

```glsl
attribute vec3 aScatterDir;
attribute vec2 aSeed;
attribute float aSize;

uniform float uTime;
uniform float uBrightness;
uniform float uOrbScale;
uniform float uScatter;
uniform float uPixelRatio;

varying float vAlpha;
varying float vDepth;

void main() {
  vec3 dir = normalize(position);

  // === Sphere surface position ===
  float radialJitter = (aSeed.x - 0.5) * 0.3 * uOrbScale;
  vec3 spherePos = dir * (uOrbScale + radialJitter);

  // Small jitter for organic border feel
  float jx = sin(uTime * 2.0 + aSeed.x * 50.0) * 0.12 * uOrbScale;
  float jy = cos(uTime * 1.8 + aSeed.y * 40.0) * 0.12 * uOrbScale;
  float jz = sin(uTime * 1.5 + aSeed.x * 30.0) * 0.08 * uOrbScale;
  spherePos += vec3(jx, jy, jz);

  // === Scatter position — particles fly outward along their unique directions ===
  // Each particle has its own scatter direction (aScatterDir) computed on init.
  // uScatter drives how far they've traveled (0 = on sphere, 1+ = scattered out).
  // We add per-particle variation so they don't all move at the same speed.
  float scatterSpeed = 0.6 + aSeed.x * 0.8;  // 0.6–1.4x speed variation
  float scatterDist = uScatter * scatterSpeed * uOrbScale * 3.0;

  // Add turbulence during scatter for organic feel
  float turbulence = uScatter * 0.5;
  float tx = sin(uTime * 3.0 + aSeed.x * 100.0) * turbulence * uOrbScale;
  float ty = cos(uTime * 2.5 + aSeed.y * 80.0) * turbulence * uOrbScale;
  float tz = sin(uTime * 2.0 + aSeed.x * 60.0 + aSeed.y * 40.0) * turbulence * uOrbScale;

  vec3 scatterOffset = aScatterDir * scatterDist + vec3(tx, ty, tz);

  // === Blend between sphere and scattered ===
  vec3 pos = spherePos + scatterOffset;

  vec4 mvPos = modelViewMatrix * vec4(pos, 1.0);

  // Point size: grows slightly during scatter for starburst glow
  float scatterSizeBoost = 1.0 + uScatter * 2.0;
  gl_PointSize = aSize * uPixelRatio * uOrbScale * scatterSizeBoost * (80.0 / -mvPos.z);
  gl_PointSize = clamp(gl_PointSize, 0.5, 12.0);
  gl_Position = projectionMatrix * mvPos;

  // Alpha: particles fade as they scatter outward
  float scatterFade = 1.0 - smoothstep(0.0, 0.8, uScatter);
  vAlpha = uBrightness * (0.5 + aSeed.y * 0.5) * scatterFade;
  vDepth = clamp(-mvPos.z * 0.002, 0.0, 1.0);
}
```

**Key design decisions:**
- `scatterSpeed` per-particle (0.6–1.4x) so they don't move in lockstep — organic starburst
- Turbulence (`tx/ty/tz`) increases with `uScatter` for chaotic energy
- `scatterSizeBoost` makes particles glow bigger as they fly out (supernova feel)
- `scatterFade` naturally fades particles as they disperse (no abrupt cutoff)
- `scatterDist` scales with `uOrbScale` so it works at any orb size

---

## CHANGE 2: Add `uScatter` to orbState and the animation loop

### In `window.SL` initialization (line ~873):

```js
orbState: {
  posX: 0, posY: 0, posZ: -400,
  scale: 1, brightness: 0,
  visible: 0,
  scatter: 0          // ← ADD THIS
}
```

### In the GSAP ticker render loop (line ~1389), add the scatter uniform update:

```js
if (orbPoints.visible) {
  orbPoints.position.set(os.posX, os.posY, os.posZ);
  orbMat.uniforms.uBrightness.value = os.brightness;
  orbMat.uniforms.uOrbScale.value = os.scale;
  orbMat.uniforms.uScatter.value = os.scatter;   // ← ADD THIS
  orbMat.uniforms.uTime.value = t;
  orbMat.uniforms.uDayNight.value = day;
  orbMat.uniforms.uPixelRatio.value = renderer.getPixelRatio();
}
```

---

## CHANGE 3: Replace `#orb-wash` with a clip-path portal reveal

### Remove the existing `#orb-wash` CSS (line ~94):

**Delete this:**
```css
#orb-wash {
  position: fixed; inset: 0; z-index: 14;
  background: #060f1a; opacity: 0; pointer-events: none;
  will-change: opacity;
}
```

**Replace with this:**
```css
#orb-wash {
  position: fixed; inset: 0; z-index: 14;
  background: #060f1a; pointer-events: none;
  clip-path: circle(0% at 50% 50%);
  will-change: clip-path;
}
```

The key insight: instead of fading a solid overlay to opacity 1, we **grow a circular clip-path from 0% to 150%** (150% ensures full coverage on ultra-wide screens). This creates the portal effect — darkness expands from the orb's center point outward in a circle, exactly matching the expanding void sphere.

### Add a CSS custom property for the clip radius

To make GSAP animation smooth, we use a CSS custom property:

```css
#orb-wash {
  position: fixed; inset: 0; z-index: 14;
  background: #060f1a; pointer-events: none;
  --portal-r: 0;
  clip-path: circle(calc(var(--portal-r) * 1%) at 50% 50%);
  will-change: clip-path;
}
```

Then GSAP animates `--portal-r` from `0` to `150`:
```js
heroOrbTL.fromTo('#orb-wash', {
  '--portal-r': 0
}, {
  '--portal-r': 150,
  duration: 0.25,
  ease: 'power2.in'
}, 0.65);
```

---

## CHANGE 4: Rewrite the hero orb timeline (the big one)

### Replace the entire `heroOrbTL` section (lines ~2525–2590)

Delete everything from `// Pin the hero — 3-beat orb transition` through the `heroOrbTL.to('#orb-wash'...` block, and replace with:

```js
// =============== PINNED ORB PORTAL TRANSITION ===============
const heroOrbTL = gsap.timeline({
  scrollTrigger: {
    trigger: '#hero',
    start: 'top top',
    end: '+=350%',          // slightly longer for 5 beats to breathe
    pin: true,
    pinSpacing: true,
    scrub: 1.2,             // slightly tighter scrub for responsiveness
    onLeave: () => {
      window.SL.orbState.visible = 0;
      gsap.set('#ocean-canvas', { zIndex: 0 });
      // Ensure portal overlay is fully open (failsafe)
      gsap.set('#orb-wash', { '--portal-r': 150 });
    },
    onEnterBack: () => {
      window.SL.orbState.visible = 1;
      gsap.set('#ocean-canvas', { zIndex: 13 });
      gsap.set('#hero', { opacity: 1 });
      gsap.set('#orb-wash', { '--portal-r': 150 });
    },
  }
});

const os = window.SL.orbState;

// ===== BEAT 1: EMERGE — Orb crests the ocean surface (0–20%) =====
// Start below the waterline (y=2, which is AT the ocean plane),
// close enough to see (posZ=-80, not -400), and tiny (scale 1).
// Rise slowly with power1 easing — heavy, gravitational.
heroOrbTL.set(os, { visible: 1 }, 0);
heroOrbTL.fromTo(os, {
  posX: 0, posY: 2, posZ: -80, scale: 1, brightness: 0, scatter: 0
}, {
  posY: 12,          // rise well above waterline
  posZ: -60,         // drift slightly closer
  scale: 2.5,        // grow modestly
  brightness: 0.7,   // glow builds
  duration: 0.20,
  ease: 'power1.out' // slow, weighty emergence
}, 0);

// ===== BEAT 2: APPROACH — Orb zooms to foreground (20–45%) =====
// Accelerating ease — builds momentum as it rushes toward camera.
heroOrbTL.to(os, {
  posY: 18,           // rises above center view
  posZ: 40,           // past the camera's near field
  scale: 6,           // commanding size
  brightness: 1.0,    // full glow
  duration: 0.25,
  ease: 'power2.in'   // accelerating — momentum builds
}, 0.20);

// Hero text fades out during approach
heroOrbTL.to('#hero .max-w-4xl', {
  opacity: 0,
  y: -30,             // slight upward drift as it fades
  duration: 0.15,
  ease: 'power2.in'
}, 0.25);

// Hero stats fade
heroOrbTL.to('#hero-stats', {
  opacity: 0,
  duration: 0.10,
  ease: 'power2.in'
}, 0.30);

// ===== BEAT 3: DISPERSE — Particles explode outward (45–65%) =====
// The orb continues expanding while particles scatter.
// This is the "starburst" moment — dramatic and alive.
heroOrbTL.to(os, {
  scale: 20,           // still expanding
  scatter: 1.0,        // full scatter
  brightness: 0.6,     // dimming as particles spread
  duration: 0.20,
  ease: 'power3.out'   // explosive start, settling end
}, 0.45);

// ===== BEAT 4: PORTAL ENGULF — Void sphere swallows the screen (65–90%) =====
// Raise ocean canvas z-index so void sphere renders over page content.
heroOrbTL.set('#ocean-canvas', { zIndex: 13 }, 0.64);

// Void sphere + scale expand massively — this is the "swallow" moment.
heroOrbTL.to(os, {
  scale: 500,          // void sphere at 0.85x this fills the entire screen
  scatter: 1.5,        // particles continue drifting outward (already faded)
  brightness: 0,       // particles fully gone
  duration: 0.25,
  ease: 'power2.inOut'
}, 0.65);

// Simultaneously, the clip-path portal overlay expands from center.
// This CSS circle grows in sync with the void sphere, creating a
// seamless handoff: 3D void sphere → 2D CSS circle of same color.
heroOrbTL.fromTo('#orb-wash', {
  '--portal-r': 0
}, {
  '--portal-r': 150,
  duration: 0.25,
  ease: 'power2.inOut'
}, 0.65);

// Hero section opacity (safety — it's already behind everything)
heroOrbTL.to('#hero', {
  opacity: 0,
  duration: 0.10,
  ease: 'none'
}, 0.70);

// ===== BEAT 5: REVEAL — Next section content emerges (90–100%) =====
// The portal overlay (#orb-wash) is now full screen at #060f1a.
// We DON'T fade it out here — onLeave handles cleanup.
// The next section (nantucket-island) naturally appears as the pin releases
// and scroll continues. The dark overlay matches the section bg perfectly.
//
// Optional: if you want content to fade UP from within the portal,
// add initial styles to the island section content:
//   gsap.set('#nantucket-island .content-elements', { opacity: 0, y: 40 });
// Then animate them in the island's own ScrollTrigger (already done).
```

---

## CHANGE 5: Adjust void sphere color to exactly match

The void sphere color must EXACTLY match `#orb-wash` and the next section's background. Currently it's `0x060f1a` which is correct. But verify the next section's CSS also uses this exact color:

```css
/* Ensure these all match exactly: */
#orb-wash { background: #060f1a; }
.bg-ocean-deep { background-color: #060f1a; }  /* already set via CSS var */
/* voidMat color: 0x060f1a — already correct */
```

If there's any mismatch (even 1 hex digit), you'll see a visible "flash" during the transition.

---

## CHANGE 6: Improve the `onLeave` / `onEnterBack` cleanup

When scrolling PAST the hero pin (into the island section), we need clean state:

```js
onLeave: () => {
  window.SL.orbState.visible = 0;
  window.SL.orbState.scatter = 0;   // reset scatter
  window.SL.orbState.scale = 1;     // reset scale
  gsap.set('#ocean-canvas', { zIndex: 0 });
  // Fade out the portal overlay to reveal the island section beneath
  gsap.to('#orb-wash', {
    '--portal-r': 0,
    duration: 0.5,
    ease: 'power2.out',
    delay: 0.05  // tiny delay so the island section is in position
  });
},
onEnterBack: () => {
  // Scrolling back up into the hero — restore portal state
  window.SL.orbState.visible = 1;
  gsap.set('#ocean-canvas', { zIndex: 13 });
  gsap.set('#hero', { opacity: 1 });
  gsap.set('#orb-wash', { '--portal-r': 150 });
},
```

---

## CHANGE 7: Camera behavior during the transition

Currently the camera gently sways: `camera.position.x = Math.sin(t * 0.08) * 3`. During the orb transition, this sway should dampen so the orb stays centered. Add this to the render loop:

```js
// In the GSAP ticker, after updating orb state:
const orbActive = os.visible > 0.5;
const swayDampen = orbActive ? Math.max(0, 1.0 - os.scale / 10.0) : 1.0;
camera.position.x = Math.sin(t * 0.08) * 3 * swayDampen;
camera.position.y = 30 + Math.sin(t * 0.12) * 1.5 * swayDampen;
```

This means: as the orb grows past scale 10, camera sway drops to zero. The orb stays perfectly centered during the portal expansion.

---

## CHANGE 8: Particle count boost for the scatter effect

4000 particles is fine for the sphere, but during scatter they spread thin. Bump to **6000** for denser starburst:

```js
const ORB_COUNT = 6000;  // was 4000
```

Also increase the max point size clamp to allow larger glow particles during scatter:

```glsl
gl_PointSize = clamp(gl_PointSize, 0.5, 16.0);  // was 8.0
```

---

## SUMMARY OF ALL FILE EDITS

| Line(s) | What | Action |
|---------|------|--------|
| ~873 | `orbState` in `window.SL` | Add `scatter: 0` property |
| ~94-97 | `#orb-wash` CSS | Replace opacity-based with clip-path circle |
| ~1214 | `ORB_COUNT` | Change `4000` → `6000` |
| ~1248 | `orbMat` uniforms | Add `uScatter: { value: 0.0 }` |
| ~1255-1290 | Orb vertex shader | Replace with new shader (scatter + turbulence) |
| ~1284 | Point size clamp | Change `8.0` → `16.0` |
| ~1378-1381 | Camera sway | Add dampen factor based on orb scale |
| ~1389 | Render loop orb update | Add `uScatter` uniform sync |
| ~2525-2590 | `heroOrbTL` timeline | Replace entirely with 5-beat version |
| ~432 | `#orb-wash` HTML | No change needed (element stays) |

---

## EASING REFERENCE

These easing choices are deliberate and inspired by award-winning scroll experiences:

| Beat | Ease | Why |
|------|------|-----|
| Emerge | `power1.out` | Slow deceleration = heavy, gravitational, rising from water |
| Approach | `power2.in` | Accelerating = building momentum, rushing toward you |
| Disperse | `power3.out` | Explosive start → gentle settle = starburst energy |
| Engulf | `power2.inOut` | Smooth acceleration into deceleration = swallowing motion |
| Reveal | n/a | Handled by pin release + next section's own animations |

---

## TESTING CHECKLIST

After implementing, verify each of these by slowly scrubbing through the scroll:

- [ ] Orb is visible cresting the waterline (not starting invisibly far away)
- [ ] Orb glows brighter as it approaches — warm white core, cyan edges
- [ ] Hero text fades out smoothly during approach, not abruptly
- [ ] Particle scatter looks organic — different speeds, different directions, turbulence
- [ ] Particles fade naturally as they scatter (not a hard cutoff)
- [ ] Void sphere darkness expands smoothly to fill the viewport
- [ ] Clip-path circle on `#orb-wash` syncs with the void sphere expansion
- [ ] No color flash between void sphere, `#orb-wash`, and next section background
- [ ] Camera sway dampens as orb grows — orb stays centered
- [ ] Scrolling back up reverses everything cleanly
- [ ] Next section (Nantucket Island) appears naturally after portal
- [ ] No janky jump or position reset when the pin releases
- [ ] Performance stays smooth — check for dropped frames in DevTools
- [ ] Works on both desktop and mobile viewport sizes

---

## PERFORMANCE NOTES

- The clip-path animation uses `will-change: clip-path` for GPU compositing
- 6000 particles with ShaderMaterial is well within WebGL budget (~0.5ms per frame)
- The `smoothstep` scatter fade in the shader is cheaper than CPU-side alpha manipulation
- Consider adding `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.5))` cap (already present) to prevent 3x retina from killing mobile performance
- The portal overlay (`#orb-wash`) clip-path is CSS-only — no Three.js cost

---

## INSPIRATION REFERENCES

Techniques drawn from:
- Codrops: "Implementing a Dissolve Effect with Shaders and Particles in Three.js" — per-particle scatter with velocity attributes
- Codrops: "How to Build Cinematic 3D Scroll Experiences with GSAP" — scroll-to-camera-path binding
- GSAP Forums: "Sections reveal with circle and mask" — clip-path circle portal reveal
- Awwwards: "3D Particle Object On-Scroll Animation" (Everstride) — particle sphere morphing on scroll
- Codrops: "SVG Mask Transitions on Scroll with GSAP and ScrollTrigger" — mask-based section transitions
