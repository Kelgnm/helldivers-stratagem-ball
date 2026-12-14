# Engineering Calculations

I used these calculations to size the spherical body, position the grooves and design the curved exterior panel. All measurements are from the CAD model. I still need to check the fit on a printed prototype.

## 1. Sphere radius

The sphere is 90 mm across. Its radius is half its diameter.

**R = 90 ÷ 2 = 45 mm**

## 2. Opening diameter

I cut the sphere 30 mm above and below its centre. Both cuts have the same diameter because they are equally far from the centre.

In a cross-section, the sphere radius (45 mm), the distance to the cut (30 mm) and the rim radius (r) form a right triangle. I used the Pythagorean theorem to find the missing side.

- Rim radius squared = 45² − 30² = 1,125 mm²
- Rim radius = √1,125 ≈ 33.54 mm
- **Outer rim diameter = 2 × √1,125 ≈ 67.08 mm**

The wall takes up some of that space. To check how much room I have for electronics, I repeated the calculation using the inner radius.

- Inner radius = 45 − 2.4 = 42.6 mm
- **Clear opening diameter = 2 × √(42.6² − 30²) ≈ 60.49 mm**

These dimensions describe the main body with the covers removed. The separate hole in the top cover is 30 mm across.

## 3. Wall thickness

I started with a 2.4 mm wall and recessed the decorative grooves by 0.6 mm.

**Wall thickness under a groove = 2.4 − 0.6 = 1.8 mm**

## 4. Circular patterns

I divided one full turn by the total number of features, including the original.

| Feature | Count | Angle between neighbours |
|---|---:|---:|
| Top cover panels | 8 | 360° ÷ 8 = 45° |
| Main body grooves | 4 | 360° ÷ 4 = 90° |

I placed the first exterior panel halfway between two grooves, at 90° ÷ 2 = **45°**.

## 5. Diagonal length of the groove

The sketch narrows from 12 mm to 3 mm over a vertical distance of 5 mm. Since the profile is symmetrical, each side moves inward by half the change in width.

- Horizontal change = (12 − 3) ÷ 2 = 4.5 mm
- **Diagonal length = √(4.5² + 5²) ≈ 6.73 mm**

This is the length in the flat sketch before projection onto the curved body.

## 6. Exterior panel clearance

I left a 0.4 mm gap between the body and the inside of the panel. The panel is 2 mm thick.

- Inner panel radius = 45 + 0.4 = 45.4 mm
- **Outer panel radius = 45.4 + 2 = 47.4 mm**

My next fit test is to print a small section of the panel and body to see whether the 0.4 mm gap works in practice.
