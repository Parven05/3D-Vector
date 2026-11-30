# 3D Geometric Vector Visualisation Tool
3D-GVViz : an interactive 3D vector tool

A single-file, zero-dependency web page for showing how vectors work. Open
`vectors-ops.html` in any modern browser (desktop or touch). There is nothing to
install or build and it needs no network connection.

It has a white background, a 3D coordinate space, and a Desmos-style sidebar. You
can define vectors by typing or dragging, then add sums, differences, dot products
and cross products on top of them.

<img width="1279" height="601" alt="image" src="https://github.com/user-attachments/assets/efd042f6-1a83-4784-881a-ae027bc49525" />

Try it yourself: https://nmiles2go.github.io/3DGVVIZ/
                 https://www.rishikeshjaiswal.com/3d-geometric-vector-visualisation-tool

## Quick start

1. Open `vectors-ops.html`. It starts with vectors `a = (3, 1, 0)` and `b = (1, 2, 0)`, and `c = a + b`.
2. Drag a vector's tip to change it, or edit its components in the sidebar.
3. Use **+ Vector** to add vectors and **+ Operation** to add sums, dot products or cross products.

## Vectors

Each vector is a row in the sidebar with a **name**, **components** and a **tail**
position. The row also shows the magnitude, for example `|a| = 3.162`.

- **Define by typing:** Edit the components, e.g. `(3, 1, 0)`. Fractions such as `1/2` work.
- **Define by dragging:** Drag the arrow's tip to resize or re-aim it.
- **Move a vector:** Drag its shaft. Parallel copies of a vector are the same vector, so slide one to any position to show this.
- **Copy:** Alt-drag a vector, press **Ctrl+D** (**⌘D** on Mac) to duplicate the selected row, or use the ⧉ button.
- **Hide or show:** Click the coloured dot in the row's left gutter.
- **Rename:** Edit the name box. Names start with a letter and may contain letters, digits, `_` and `'`. They must be unique.
- **Select:** Click an arrow or its row. The selected vector is highlighted. There is no circle at its tip.
- **Delete:** Click × on the row, or press Delete or Backspace while a row is selected.

**Snapping** is on by default. While you drag, the tip or tail snaps to the origin,
to the ends of other vectors and results, and to the grid. Toggle it with the
**Snap** button.

## Operations

Open **+ Operation ▾** and choose a type. Type the expression in the row's
expression box.

| Operation | Example input | Result |
|---|---|---|
| Sum / difference | `a + b`, `a - b`, `2a - c/2` | A vector. Drawn as a dotted tip-to-tail chain (the faint dotted arrows) plus a dotted arrow for the result. |
| Dot product | `a · b`, `a . b`, `a dot b` | A number, plus the angle between the vectors. Nothing is drawn. Selecting the row highlights the two vectors it uses. |
| Cross product | `a × b`, `a x b`, `a ^ b`, `a cross b` | A vector perpendicular to both, drawn as a dotted teal arrow. Its magnitude is the area of the parallelogram the two vectors make. |

Notes:

- Operands can have coefficients: `2a`, `-b`, `0.5*c`, `a/2`. Coefficients are capped at 100.
- Sums and differences accept any number of terms. Dot and cross products take exactly two.
- Sum and cross rows show their result components and magnitude, for example `= (4, 3, 0)` and `|a + b| = 5`.
- **Result vectors are movable.** Drag a result's arrow to place it anywhere. This pins its tail, and the **tail** box shows the position. Click **↺ follow tail** to unpin it so it goes back to starting at the first vector's tail.

### Using results in other operations

Sum and cross rows are given a name automatically (the next free letter), shown
in the `name =` box. You can use that name anywhere a vector name is allowed.

```
a = (3, 1, 0)    b = (1, 2, 0)
c = a + b                   → (4, 3, 0)
d = c × a                   → (0, 0, -5)
e = d + c                   → (4, 3, -5)
```

- Results are **live**. Change `a` and everything built on it updates.
- Renaming a vector or result updates the expressions that use it.
- Clear a result's name if you want its arrow on the canvas to show the expression (such as `a + b`) instead of the name.
- A definition that depends on itself, directly or through other rows, shows an error ("… is defined in terms of itself") and nothing hangs.
- Dot products give a number, so they can't be named or reused.

## Camera and views

| Control | Action |
|---|---|
| **3D / XY / YZ / XZ** | Free 3D view, or a fixed view looking straight at one coordinate plane. In a plane view the camera is locked, which suits 2D work. |
| Drag background | Orbit the camera (3D). The camera can go below the XY plane. |
| Scroll, or pinch | Zoom |
| Two-finger drag | Pan |
| **Reset view** | Back to the default camera and zoom |
| **Range ±** | Set the axis and grid length (1–100). The view zooms to fit. Clear the box for automatic range. |

Axes are coloured: **x** red, **y** green, **z** blue, with `+x / −x` style badges.

**Depth while dragging.** In the 3D view, dragging moves a vector in a plane facing
the camera. Hold **Shift** while dragging to move along the depth direction
instead. In the plane views, dragging stays in that plane.

## Limits

- Every component of every vector and tail is limited to **±100**. Larger typed or dragged values are clamped.
- You can't zoom out past the point where a (100, 100, 100) vector fits on screen.

## Keyboard shortcuts

| Key | Action |
|---|---|
| Ctrl+D / ⌘D | Duplicate the selected row |
| Delete / Backspace | Delete the selected row (when not typing in a box) |
| Esc | Deselect, or close the Operation menu |
| Enter | Leave the box you are editing |
| Alt-drag | Drag a copy of a vector |
| Shift-drag | Move along the depth direction (3D view) |

## Files

- `vectors-ops.html` is the whole tool: HTML, CSS and JavaScript in one file. It draws everything on a 2D canvas and uses no libraries.

## Known limitations

- Expressions support `+`, `-`, coefficients and `/` division by a number. They do not support parentheses, scalar variables or nested operations inside one row. Use a named result and a second row instead.
- Very large numbers are clamped to ±100 and not rejected.
