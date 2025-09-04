# Special Effects

This page lists the special visual effects currently implemented in the repository and how to use them in a theme JSON.

> Note: The information below is based on the current code. Additional effects may be added later.  
> Code search results are limited; if you add a new effect, please update this page.

---

## Overview

| Effect ID | Name (Descriptive) | What It Does | Uses Parameters |
|----------|--------------------|--------------|-----------------|
| 0 | (None) | No extra effect; base SkyPrompt rendering only. | — |
| 1 | Layered Gradient Arcs (a.k.a. “Viny Arcs”) | Draws up to three glowing, semi‑circular gradient arcs behind/around the prompt cluster. | integers, floats, bools |

---

## Effect 1: Layered Gradient Arcs

A decorative, layered half‑circle motif composed of up to three arcs (outer glow, mid arc, inner arc). Each layer can be individually enabled or disabled and colored.

### Visual Layout

- The arcs span a half circle (180°) by default (π radians).
- They originate offset slightly from the prompt center (the code subtracts half the radius on X, so the arcs appear to the left side forming a frame).
- Three nested radii:
  - Outer radius: base
  - Middle radius: outer − 20 * resolutionScale
  - Inner radius: outer − 40 * resolutionScale

### Theme JSON Parameters

All parameters for this effect are supplied through the standard “specials” arrays in the theme:

| Array | Index | Meaning | Default (if missing) |
|-------|-------|---------|-----------------------|
| special_integers | 0 | Outer (glow) arc color | IM_COL32(255,204,0,255) |
| special_integers | 1 | Middle arc color | IM_COL32(200,160,0,255) |
| special_integers | 2 | Inner arc color | IM_COL32(200,160,0,255) |
| special_floats | 0 | X offset applied to arc center (scaled by resolution) | 0.0 |
| special_floats | 1 | Y offset applied to arc center (scaled by resolution) | 0.0 |
| special_bools | 0 | Enable inner arc (drawn last) | true |
| special_bools | 1 | Enable middle arc | true |
| special_bools | 2 | Enable outer glow arc (drawn first) | true |
| special_strings | (any) | Currently unused by this effect | — |

(Providing fewer entries is fine; unspecified ones fall back to defaults.)

### Color Format

Values are treated as raw 32‑bit integers passed to ImGui.  
You may write them as decimals.


## Adding More Effects

If you implement a new effect:
1. Assign a new unused integer ID.
2. Add a switch/case (or registration) in the rendering code.
3. Read parameter arrays defensively:
   - Check `size()` before indexing
   - Provide defaults mirroring this document’s style
4. Document the mapping here (new table row + its own section).
5. (Optional) Include a JSON example.

---

Need another effect documented? After you add it to the code, update this page accordingly.
