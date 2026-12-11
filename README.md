# In-situ uniaxial tensile stage (concept)

3D viewer: https://donghyeonlee98.github.io/tensile-stage-3d/ (Korean: add `?lang=ko`, or use the 한국어 button)

A small stage that stretches a flexible wide-bandgap perovskite strip (5 mm wide, 20 mm gauge) in one direction while it is lit by an LED and mapped by nano-XRF, PL or XRD.

- One left/right-hand M6×0.5 screw moves both jaws apart by the same amount, so the strip centre stays in place. One turn opens the gap by 1.0 mm; one 1° dial step is 2.8 µm (0.014 % strain on a 20 mm gauge).
- Two MGN9-size rails sit behind the strip, left and right, so the beam path and the rear LED path through the middle stay open. The stretch axis is vertical at the beamline so the detector side (+X) stays clear.
- The +Y jaw floats on four leaf springs and pulls through a 100 N in-line load cell with an adjustable overload stop.
- Strain is measured on the strip with fiducial markers; the screw reading is only a coarse setting.

Geometry checks from the CAD: no solid clashes over the whole travel, detector rays 20–45° clear, incident and transmitted beam clear, rear LED path clear.

Status: design draft (December 2026). Rails, screw, load cell, bearings and contacts use assumed sizes until vendor drawings are checked. Not for fabrication yet.

The page is a single self-contained `index.html` (three.js r140 and the model embedded, no external requests).
