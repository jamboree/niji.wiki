## Basics

Before we show you some code, there're some important things that need to clarify:

### Path

Path is more than a collection of points, it's a series of commands.
Path commands are listed below:

| Command  | Description            |
|:---------|:-----------------------|
| move_to  | move to some point     |
| line_to  | line to some point     |
| quad_to  | quadratic bezier curve |
| cubic_to | cubic bezier curve     |
| end_line | cut the path           |
| end_poly | close the path         |

A path that starts with `move_to` and ends with either `end_line` or `end_poly` is said to be complete, otherwise it's incomplete. Incomplete paths should only be used when composing a path.

A path may contain subpaths, an undividable path is called a 'figure'. A figure is either open or closed, an open figure is known as line-segments. Note that a closed figure is not the same as an open figure which has its last point and first point overlapped.

### Winding

A closed figure could be either clockwise(CW) or counter-clockwise(CCW). In niji, we use CCW as the normal direction, and CW as the reverse, that is, a positive polygon should appear in CCW, and a hole should appear in CW.

Winding is undefined for open figures or figures that have self-intersections.

### Coordinate

Niji uses [Cartesian coordinate system](http://en.wikipedia.org/wiki/Cartesian_coordinate_system), it's irrelevant to what the coordinate system your rendering backend really uses. When we say CCW, we mean it's CCW in Cartesian coordinate, not what it really appears on your screen, if the device coordinate is up-side-down, then a CCW path will appear CW to you but it's still considered CCW.

## How to read the code

Throughout this tutorial, the following is assumed to be used:

```c++
using namespace boost::niji;
```

For demonstration, a simple SVG canvas is provided in the example, but bear in mind that it's not part of this library.

```c++
svg::canvas canvas(file, 1000, 1000); // a 1000 x 1000 canvas writing to file
canvas.stroke({1, svg::rgb()}); // black stroke with width 1
```
## Let's draw something
TODO...