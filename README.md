# 3D Geometric Vector Visualisation Tool

## 3D-GVViz: an interactive 3D vector tool

A single-file, zero-dependency web page for showing how vectors work. Open `vectors-ops.html` in any modern browser (desktop or touch). There is nothing to install or build and it needs no network connection.

It has a white background, a 3D coordinate space, and a Desmos-style sidebar. You can define vectors by typing or dragging, then add sums, differences, dot products and cross products on top of them.

<img width="2557" height="1201" alt="image" src="https://github.com/user-attachments/assets/dc998eb0-c257-42e6-bb82-7032acd849b6" />

## Try it yourself

https://nmiles2go.github.io/3DGVVIZ/

## Quick start

1. Open `vectors-ops.html`. It starts with vectors `a = (3, 1, 0)` and `b = (1, 2, 0)`, and `c = a + b`.
2. Drag a vector's tip to change it, or edit its components in the sidebar.
3. Use **+ Vector** to add vectors and **+ Operation** to add sums, dot products or cross products.

## Vectors

Each vector is a row in the sidebar with a name, a definition and a tail position. The row also shows the magnitude, for example `|a| = 3.162`. The tail box appears when the row is selected.

- **Define by typing:** Edit the definition, using numbers or expressions (see below).
- **Define by dragging:** Drag the arrow's tip to resize or re-aim it.
- **Move a vector:** Drag its shaft. Parallel copies of a vector are the same vector, so slide one to any position to show this.
- **Copy:** Alt-drag a vector, press Ctrl+D (⌘D on Mac) to duplicate the selected row, or use the ⧉ button.
- **Hide or show:** Click the coloured dot in the row's left gutter.
- **Rename:** Edit the name box. Names start with a letter and may contain letters, digits, `_` and `'`. They must be unique.
- **Select:** Click an arrow or its row. The selected vector is highlighted. There is no circle at its tip.
- **Delete:** Click × on the row, or press Delete or Backspace while a row is selected.

**Snapping** is on by default. While you drag, the tip or tail snaps to the origin, to the ends of other vectors and results, and to the grid. Toggle it with the **Snap** button.

### Typing components

| You type | Meaning |
| --- | --- |
| `(3, 1, 0)`, `[3, 1, 0]`, `<3; 1; 0>`, `3 1 0` | The same vector written four ways |
| `(3, 1)` | Two components, so z = 0 |
| `(1/2, 2^3, √4)` | Fractions, powers and roots |
| `(2pi, sqrt(2), sin(30°))` | Constants and functions |

- **Operators:** `+`, `-`, `*`, `/`, `^` and parentheses. Implicit multiplication such as `2pi` works.
- **Constants:** `pi` (or `π`) and `e`.
- **Functions:** `sqrt` (or `√`), `abs`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `ln` and `log` (base 10).
- **Angles:** Radians, unless marked with `°`.

### Defining a vector from other vectors

A vector's definition can use other vectors and named results, for example `2a + (1,0,0)`, `a/2 - b` or `(a+b)*2`.

- The vector stays live: it updates when anything it uses changes. The row shows its current value.
- Dragging its tip, or typing plain numbers, replaces the formula with fixed components. Dragging its shaft moves it and keeps the formula.
- You cannot multiply two vectors here. Use **+ Operation** for `a · b` or `a × b`.
- Inside a component tuple such as `(x, y, z)`, each entry must be a number, so vector names cannot be used there.
- Outside a tuple, a vector's name takes priority over a constant. For example, if a vector is named `e`, then `e` means that vector.

An unreadable definition is marked in red. If you leave the box without fixing it, the previous definition is restored.

## Operations

Open **+ Operation ▾** and choose a type. The new row is filled in using your first two vectors; edit the expression in its expression box.

| Operation | Example input | Result |
| --- | --- | --- |
| Sum / difference | `a + b`, `a - b`, `2a - c/2` | A vector. Drawn as a dotted tip-to-tail chain (the faint dotted arrows) plus a near-black dotted arrow for the result. |
| Dot product | `a · b`, `a . b`, `a dot b` | A number, plus the angle between the vectors. Nothing is drawn. Selecting the row highlights the two vectors it uses. |
| Cross product | `a × b`, `a x b`, `a ^ b`, `a cross b` | A vector perpendicular to both, drawn as a dotted grey arrow. Its magnitude is the area of the parallelogram the two vectors make. |

Notes:

- Operands can have coefficients: `2a`, `-b`, `0.5*c`, `a/2`. Coefficients are capped at 100.
- Sums and differences accept any number of terms. Dot and cross products take exactly two.
- Sum and cross rows show their result components and magnitude, for example `= (4, 3, 0)` and `|a + b| = 5`.
- When typing `x` for a cross product, put a space on each side of it.

**Result vectors are movable.** Drag a result's arrow to place it anywhere. This pins its tail, and the tail box shows the position. Click **↺ follow tail** to unpin it so it goes back to starting at the first vector's tail.

### Using results in other operations

Sum and cross rows are given a name automatically (the next free letter), shown in the **name =** box. You can use that name anywhere a vector name is allowed.

```
a = (3, 1, 0)    b = (1, 2, 0)
c = a + b                   → (4, 3, 0)
d = c × a                   → (0, 0, -5)
e = d + c                   → (4, 3, -5)
```

- Results are live. Change `a` and everything built on it updates.
- Renaming a vector or result updates the expressions that use it.
- Clear a result's name if you want its arrow on the canvas to show the expression (such as `a + b`) instead of the name.
- A definition that depends on itself, directly or through other rows, shows an error ("… is defined in terms of itself") and nothing hangs.
- Dot products give a number, so they can't be named or reused.

## Camera and views

| Control | Action |
| --- | --- |
| 3D / XY / YZ / XZ | Free 3D view, or a fixed view looking straight at one coordinate plane. In a plane view the camera doesn't rotate, which suits 2D work. |
| Drag background | Orbit the camera (3D) or pan (plane views). The camera can go below the XY plane. |
| Right-drag or middle-drag | Pan |
| Scroll, or pinch | Zoom |
| Two-finger drag | Pan |
| Flip x / y / z | Swap the + and − directions of that axis on screen. Vector components don't change. |
| Reset view | Back to the default camera and zoom (or fitted to the set range). Flipped axes stay flipped. |
| Range ± | Set the axis and grid length (1–100, whole numbers). The view recentres and zooms to fit. Clear the box for automatic range. |

Axes are coloured: x red, y green, z blue, with +x / −x style badges.

**Mirrored axes.** With one or all three axes flipped, the display is mirrored, so `a × b` follows the left-hand rule on screen. A hint at the bottom of the canvas says so.

**Depth while dragging.** In the 3D view, dragging usually keeps z fixed and moves the point parallel to the XY plane. When you look nearly side-on, it moves in a vertical plane instead, keeping x or y fixed. Hold Shift while dragging to change only the coordinate that was held fixed. In the plane views, dragging stays in that plane.

## Limits

- Every component of every vector and tail is limited to ±100. Larger typed or dragged values are clamped, not rejected.
- You can't zoom out past the point where a (100, 100, 100) vector fits on screen.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Ctrl+D / ⌘D | Duplicate the selected row |
| Delete / Backspace | Delete the selected row (when not typing in a box) |
| Esc | Deselect (when not typing in a box), or close the Operation menu |
| Enter | Leave the box you are editing |
| Alt-drag | Drag a copy of a vector or result |
| Shift-drag | Move along the held coordinate (3D view) |

## Files

`vectors-ops.html` is the whole tool: HTML, CSS and JavaScript in one file. It draws everything on a 2D canvas and uses no libraries.

## Known limitations

- Operation rows support `+`, `-`, coefficients and `/` division by a number. They do not support parentheses, functions or nested operations inside one row. Use a named result and a second row instead. Vector definitions are more flexible (see [Typing components](#typing-components)).
- There are no user-defined scalar variables.
- Your work is not saved. Reloading the page restores the starting vectors.
