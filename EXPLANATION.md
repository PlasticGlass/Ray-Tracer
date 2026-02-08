# Ray Tracer - Project Explanation

## What Does This Project Do?

This is a **ray tracer** written in C++. It generates a photorealistic image of a 3D scene
containing spheres by simulating how light bounces around a scene. The output is a 1280x720
`.ppm` image file.

```
┌──────────────────────────────────────────────────────┐
│                  Final Output                        │
│                                                      │
│   A rendered image with:                             │
│   - 5 spheres (red, tan, and glass/mirror)           │
│   - 3 point lights casting shadows                   │
│   - Reflections bouncing between surfaces            │
│   - Specular highlights (shiny spots)                │
│   - A sky-blue background                            │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## Project Structure

```
Ray-Tracer/
│
├── ray_tracer.cpp    ← Main program: rendering loop, lighting, shadows, reflections
├── structs.h         ← Data types: Material, Light, Ray, Sphere, Intersection
├── geometry.h        ← Vector math library (Vec3f, dot product, cross product, etc.)
├── run.sh            ← Build script: compiles with g++ and runs the program
├── image.ppm         ← Output image (generated when you run the program)
└── progress_images/  ← Screenshots showing development progression
```

---

## How It Works - The Big Picture

The core idea: **shoot a ray from a camera through each pixel on an imaginary screen.
If the ray hits an object, figure out what color that pixel should be.**

```
        Camera (Eye)
            *
           /|\
          / | \
         /  |  \
        /   |   \
   ────/────|────\────  ← Image Plane (the screen, 1280x720 pixels)
      /     |     \
     /      |      \
    /       |       \
   ▼        ▼        ▼   ← Rays shot through each pixel

  ╭───╮         ╭───╮
 │     │       │     │    ← Spheres in the scene
  ╰───╯         ╰───╯
```

### Step-by-step pipeline:

```
┌──────────┐    ┌───────────┐    ┌──────────┐    ┌────────────┐    ┌────────────┐
│  Set up  │───▶│ For each  │───▶│ Cast ray │───▶│  Compute   │───▶│ Write to   │
│  scene   │    │  pixel    │    │ into     │    │  color     │    │  .ppm file │
│          │    │  (x, y)   │    │  scene   │    │  (Phong +  │    │            │
│ Spheres  │    │           │    │          │    │  shadows + │    │            │
│ Lights   │    │           │    │          │    │  reflect)  │    │            │
│ Materials│    │           │    │          │    │            │    │            │
└──────────┘    └───────────┘    └──────────┘    └────────────┘    └────────────┘
```

---

## The Math - Explained Simply

### 1. Rays

A ray is just a line with a starting point and a direction:

```
    Point on ray = Origin + t * Direction

    Origin (O)                     Direction (D)
        *─────────────────────────────────▶
        |         t=0.5       t=1.0
        |           ●           ●
        t=0
```

`t` is like a "time" parameter. At `t=0`, you're at the origin. As `t` grows, you move
further along the ray. `point_at_time(t)` gives you the exact 3D coordinate.

### 2. Ray-Sphere Intersection (When does a ray hit a sphere?)

A sphere is defined by a **center** point `C` and a **radius** `R`. Any point `P` on the
sphere satisfies:

```
    (P - C) · (P - C) = R²

    "The distance from P to the center equals the radius"
```

Substitute the ray equation `P = O + tD` into this:

```
    (O + tD - C) · (O + tD - C) = R²
```

This expands into a **quadratic equation** (like `ax² + bx + c = 0` from algebra):

```
    a = D · D           (direction dotted with itself)
    b = 2(O - C) · D    (how the ray origin relates to the sphere center)
    c = (O - C)·(O - C) - R²

    Discriminant = b² - 4ac
```

```
    Discriminant < 0          Discriminant = 0         Discriminant > 0
    ─────────────────         ────────────────         ─────────────────
    Ray MISSES sphere         Ray GRAZES sphere        Ray HITS sphere
                              (tangent, 1 point)       (enters & exits, 2 points)

         ╭───╮                    ╭───╮                    ╭───╮
        │     │                  │  ●──────▶              │● ● │──▶
         ╰───╯  ──▶              ╰───╯                    ╰───╯
                                 (t1 = t2)               (t1 and t2)
```

The program picks the **closest** intersection (smallest positive `t`) because that's the
point you'd actually see.

### 3. Surface Normals

The **normal** at an intersection point is a vector pointing straight out from the surface.
For a sphere, it always points from the center to the surface point:

```
              Normal (N)
                 ↑
                 |
           ╭─────●─────╮
          │      |       │
          │      ● Center│
          │              │
           ╰────────────╯
              Sphere

    Normal = (Intersection Point - Center)
    Then normalize it (make length = 1)
```

Normals are essential for computing how light interacts with the surface.

### 4. Phong Lighting Model

This is the algorithm that determines the color at each point. It combines three components:

```
    Final Color = Ambient + Diffuse + Specular

    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
    │   Ambient   │ + │   Diffuse   │ + │  Specular   │
    │             │   │             │   │             │
    │ Base color  │   │ Matte light │   │ Shiny spot  │
    │ even in     │   │ (depends on │   │ (bright     │
    │ shadow      │   │  angle of   │   │  highlight) │
    │             │   │  surface    │   │             │
    │             │   │  to light)  │   │             │
    └─────────────┘   └─────────────┘   └─────────────┘
```

#### Ambient
A constant small amount of light so objects aren't pure black in shadow.

```
    Ambient = material.ambient * material.colour
```

#### Diffuse (Matte Surfaces)
How much light a surface receives depends on its **angle** relative to the light source.
A surface facing the light directly gets the most light. A surface tilted away gets less.

```
      Light                Light                Light
        ↓                    ↘                     →
    ────────────         ────────────          ────────────
    Full brightness      Medium brightness     No brightness
    (N · L = 1)          (N · L = 0.5)         (N · L = 0)

    N = surface normal (points "up" from surface)
    L = direction toward the light

    Diffuse = max(0, N · L) * light_intensity
```

The **dot product** `N · L` measures how aligned two vectors are:
- `1.0` = perfectly aligned (facing the light head-on)
- `0.0` = perpendicular (light grazes the surface)
- negative = facing away (clamped to 0, no light contribution)

#### Specular (Shiny Highlights)
The bright shiny spot you see on polished surfaces. It depends on whether the reflected
light direction lines up with where you're looking from.

```
        Light (L)          Normal (N)        Reflected (R)
              ↘               ↑                ↗
                ↘             |              ↗
                  ↘           |            ↗
    ───────────────●──────────────────────────── Surface
                   Intersection Point

    R = 2(L · N)N - L    ("mirror" L across N)

    Specular = (R · View)^shininess * specular_coefficient

    Low shininess (10)  = broad, soft highlight
    High shininess (50) = tight, sharp highlight
```

### 5. Shadows

To check if a point is in shadow, shoot a new ray from the intersection point toward
each light source. If that ray hits another object, the point is in shadow from that light.

```
    Light ☀
      ↑
      |            ← Shadow ray (does it reach the light?)
      |
    ╭─●──╮        ← Intersection point
   │      │
    ╰────╯

    If shadow ray hits another sphere before reaching the light:
        → Point is in shadow (skip this light's contribution)

    ╭───╮
   │     │  ← Blocking object
    ╰───╯
      |
    ╭─●──╮
   │      │  ← This point is in shadow
    ╰────╯
```

A tiny offset (`0.0000001`) is added along the normal when spawning shadow rays to prevent
a surface from shadowing itself (a common artifact called "shadow acne").

### 6. Reflections

For mirror-like surfaces (like the `glass` material with `reflectiveness = 0.9`), the
program shoots a new ray in the **reflected direction** and recursively computes what
color that reflected ray sees.

```
    Incoming Ray ──────▶ ●  ← Hit point on mirror sphere
                         │╲
                 Normal  │  ╲  Reflected Ray
                    ↑    │   ╲
                    |    │    ╲
                    |    │     ▼
                    |    │      ● ← Hits another object
                    |    │         (color of THIS is blended
                    |    │          into the mirror's pixel)

    Reflected Direction = 2((-D) · N) * N - (-D)
    (Mirror the incoming direction across the surface normal)
```

This is **recursive** - a reflected ray can hit another reflective surface, bouncing up
to 4 times (`MAX_RECURSION_DEPTH = 4`) to prevent infinite loops.

```
    Depth 0: Camera ray hits glass sphere
       └─▶ Depth 1: Reflected ray hits red sphere
              └─▶ Depth 2: (red sphere isn't reflective, stop)
                    Return red sphere's color back up the chain
```

### 7. Camera and Perspective Projection

The camera sits at the origin `(0, 0, 0)` looking down the **negative Z axis**. The
"virtual screen" is 1 unit away (at `z = -1`).

```
                          ┌─────────────────────┐
                          │                     │
                          │   Virtual Screen    │
    Camera ●──────────────│   (z = -1)          │
    (0,0,0)               │                     │
                          │  1280 x 720 pixels  │
                          └─────────────────────┘
              1 unit away
```

Each pixel `(i, j)` is mapped to a 3D direction:

```
    x =  (2*(i+0.5)/width  - 1) * aspect_ratio * tan(fov/2)
    y = -(2*(j+0.5)/height - 1) * tan(fov/2)
    z = -1

    - (i+0.5)/width  → maps pixel to [0, 1]
    - 2*(...) - 1     → remaps to [-1, 1]  (center of screen = 0)
    - * aspect_ratio   → corrects for non-square images (1280/720)
    - * tan(fov/2)     → controls field of view (90 degrees here)
    - y is negated     → screen Y goes down, but world Y goes up
```

---

## The Scene

```
    Top-down view (X-Z plane):                 Side view (Y-Z plane):

           z=-15    z=-18      z=-25  z=-30         Light2 ☀ (y=50)
             |        |          |      |
             |        |          |      |
    Light3 ☀ |        |          |  ☀ Light2           ●  ● (y=5)
   (z=30)    |        |          |      |              │  │
             ●        ●          |  ●  ●               │  │
    Camera  (r=4)   (r=4)      (r=1)(r=6)             │  │
      ● ─ ─ red    glass       tan  red               ●  (y=0)
   (z=0)     |        |          |   ●                 │ tan (r=1)
             |        |          |  (r=4)              │
             |        |          |  tan            Camera ● (y=0)
    Light1 ☀ |        |          |      |
   (z=20)    |        |          |      |
```

### Materials:

| Name    | Color             | Ambient | Specular | Shininess | Reflectiveness |
|---------|-------------------|---------|----------|-----------|----------------|
| `red`   | (0.3, 0.1, 0.1)  | 0.8     | 0.1      | 10        | 0.0 (matte)    |
| `mat`   | (0.4, 0.4, 0.3)  | 0.1     | 0.3      | 40        | 0.0 (matte)    |
| `glass` | (0.1, 0.1, 0.1)  | 0.0     | 1.0      | 50        | 0.9 (mirror)   |

---

## Putting It All Together

```
  For each pixel (i, j) in 1280x720:
  │
  ├─▶ Compute ray direction from camera through pixel
  │
  ├─▶ cast_ray(ray, spheres, lights):
  │     │
  │     ├─▶ Check intersection with each sphere
  │     │     └─▶ Use quadratic formula (ray-sphere math)
  │     │
  │     ├─▶ If hit: compute lighting
  │     │     │
  │     │     ├─▶ For each light:
  │     │     │     ├─▶ Shadow test (trace ray toward light)
  │     │     │     ├─▶ Diffuse:  N · L
  │     │     │     └─▶ Specular: (R · V)^shininess
  │     │     │
  │     │     ├─▶ If reflective: recursively cast reflected ray
  │     │     │
  │     │     └─▶ Return: color * (diffuse + ambient)
  │     │                + white * specular
  │     │                + reflected_color * reflectiveness
  │     │
  │     └─▶ If miss: return sky blue (0.298, 0.706, 0.984)
  │
  └─▶ Store color in framebuffer[i + j*width]

  Write framebuffer to image.ppm (PPM P6 binary format)
```

---

## How to Build and Run

```bash
./run.sh
# or manually:
g++ -std=c++11 -o out ray_tracer.cpp geometry.h structs.h
./out
# Output: image.ppm
```
