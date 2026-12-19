# Fluid Dynamics Simulation

A 2D dye and velocity solver in a single HTML file. It follows Jos Stam's stable-fluid method: velocity is diffused, projected to stay divergence-free (incompressible), then advected through itself by tracing each grid cell backwards along the flow. Three dye channels ride that same velocity field, which is how the ink swirls, folds, and mixes without ever blowing up numerically.

Play: https://shimrana00-ux.github.io/fluid-dynamics/

![Fluid Dynamics Simulation demo](demo.svg)

## Playing with it

- **Drag** through the water to stir — your cursor injects both ink and momentum, interpolated along the stroke so fast drags stay smooth
- **Tap** to drop a concentrated blob of ink
- **Ink burst** fires nine random colored jets into the tank
- Leave it alone for a few seconds and it stirs itself gently

## Controls

- **Brush size** — radius of the ink/force splat
- **Stir force** — how much momentum your drag adds
- **Ink amount** — dye density per stroke
- **Fade rate** — how quickly old ink dissolves; set it to 0 and the tank keeps every color you ever added
- **Ink swatches** — pick a fixed color, or leave **Rainbow ink** on and the hue cycles as you drag

The solver runs on a 120 × 72 grid and is upscaled with smoothing, which keeps it fast while looking soft and liquid.

## Running it locally

Open `index.html` in any browser. Single file, no dependencies.

Built by Shimran Alam.
