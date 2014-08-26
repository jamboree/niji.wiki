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
svg::canvas canvas(file, 1000, 1000); // a 1000 x 1000 canvas
canvas.stroke({1, svg::rgb()}); // black stroke with width 1
```
## Let's draw something
Predefined graphic objects are located under `boost/niji/graphic/`, and they are class templates parameterized with the coordinate type, for example, to draw a `round_rect`, you include

```c++
#include <boost/niji/graphic/rect.hpp>
```

which defines both `round_rect` and `bevel_rect`, then you write

```c++
// draw a 100 x 100 round_rect with radius 10
canvas.draw(round_rect<double>({0, 0, 100, 100}, 10));
```

A `round_rect` will then be drawn, no surprise. You can also define your custom graphic objects, but we'll come to that later.

## Use geometries

Anything that models 1D or 2D geometry concepts defined by Boost.Geometry is also a valid niji path, all you need to do is to include the corresponding headers, which are located under `boost/niji/adapted/`, for example, to draw a box:

```c++
#include <boost/niji/adapted/box.hpp> // box as path
#include <boost/niji/support/box.hpp> // our box model
...
canvas.draw(box<ipoint>{0, 0, 800, 600});
```

You can use your own box type as long as it's adapted to Boost.Geometry.

## Define a path

Graphic objects and geometries let you draw some fixed shapes easily, but more often, you'll need to define your paths dynamically. `path` is the standard container for the exact purpose. To use it, include:

```c++
#include <boost/niji/path.hpp>
```

It's templated with the point type, to instantiate a path:

```c++
path<dpoint> p;
```

`dpoint` is just a point type defined by niji, you can use your own point type as long as it's adapted to Boost.Geometry.

We can join points or curves to a path:

```c++
p.join({0, 0}); // join a point
p.join_range({{1, 2}, {3, 4}, {5, 6}}); // join a range of points
p.join_quad({100, 40}, {150, 60}, {180, 30}); // join a quad curve
p.join_cubic({10, 10}, {30, 60}, {70, 0}, {100, 40}); // join a cubic curve
```

To end a figure, call either:

```c++
p.cut(); // end an open figure
p.close(); // end a closed figure
```

If neither `cut` nor `close` is called for the last figure, it's considered open.

In constrast to many grahpic libraries, we don't provide operations such as `move_to` and `line_to` in the interface of path, instead, you just join the points you need in a way more like using STL containers, this allows very efficient path manipulation.

You can even add another path:

```c++
p.add(ellipse<double>({}, 50)); // add a circle
```

## Use views

An interesting feature in niji is that you can apply views to a path, like the way people use adaptors in Boost.Range. Views reside in `boost/niji/view/`, for example, to draw a dashed path:

```c++
#include <boost/niji/view/dash.hpp>
...
canvas.draw(path | views::dash<double>({6, 2}));
```

Views are pipeable, you can do `path | view1 | view2 | ...` as many as you want. You can define your own views as well, you'll see that later.

## Under the hood

How does `canvas` know how to draw an arbitrary path, does it have to implement all `draw(ellipse)`, `draw(box)`, `draw(path)`, etc...? Of course not! While it's the approach taken by the traditional graphics libraries which only support a limited set of graphics, providing functions like `drawCircle`, `drawRect`, `drawPath`, etc..., which are, unfortunately, not extensible/composable. If you want to draw an arbitrary path, the only way you can do with these libs is to call the path commands directly (e.g. `moveTo`, `lineTo`, etc...), or form a path object. Strictly speaking, you can write a helper function such as `drawXXX` which calls the path commands to extend the basic graphics set, but still, that won't be composable.

Niji is designed to be highly extensible, composable and reusable, so `canvas` doesn't have to know how to draw the paths at all, the paths know how to draw themselves! There're 2 important things behind the scene for the mechanism to work: `iterate` and `sink`.

In STL, people use iterators, while in niji, we use visitors, `iterate` drives the visitor, and `sink` is the visitor itself, which handles the path commands. You can look into the implementation of `canvas::draw`, it's so simple that I can quote the full code here:

```c++
template<class Path>
void draw(Path const& path)
{
    out << "<path d=\"";
    iterate(path, basic_svg_sink<Ostream>(out));
    out << "\" " << _brush << ' ' << _pen << " />";
}
```

## Implement a path

A native path in niji looks like this:

```c++
struct Path
{
    using point_type = /*...*/;
    
    template<class Sink>
    void iterate(Sink& sink) const;
    
    // [optional]
    template<class Sink>
    void reverse_iterate(Sink& sink) const;
};
```

* A member typedef `point_type` is required, which is the point type that the path passes to the sink.
* A member function `iterate` is required, which instructs `sink` how to draw the path.
* A member function `reverse_iterate` is optional, which is for reverse iteration. By reverse, it only requires closed figures to appear in reverse direction, that is, CCW to CW and vice versa. If not provided, the default implementation will be used.

For example, let's implement an `arrow` path:

```c++
template<class T>
struct arrow
{
    using point_type = boost::niji::point<T>;
    
    T r;
    
    explicit arrow(T r) : r(r) {}
    
    template<class Sink>
    void iterate(Sink& sink) const
    {
        using namespace boost::niji::command;
        sink(move_to, point_type{});
        sink(line_to, point_type{-r, -r});
        sink(line_to, point_type{2 * r, 0});
        sink(line_to, point_type{-r, r});
        sink(end_poly);
    }
};
```

Straight forward, isn't it? Now you can use `arrow<double>(3.5)` to generate an arrow.

## Implement a view

Defining a view is no harder than defining a path in syntax:

```c++
struct View : view<View>
{
    // [optional]
    template<class Path>
    using point_type = /*...*/;
        
    template<class Path, class Sink>
    void iterate(Path const& path, Sink& sink) const;
    
    // [optional]
    template<class Path, class Sink>
    void reverse_iterate(Path const& path, Sink& sink) const;
};
```

* A member template alias `point_type` is optional, default is the point type of `Path`.
* A member function `iterate` is required.
* A member function `reverse_iterate` is optional.

## Implement a sink

Sink is the path visitor, which handles the path commands:

```c++
struct Sink
{
    template<class Point>
    void operator()(move_to_t, Point const& pt) const;
    
    template<class Point>
    void operator()(line_to_t, Point const& pt) const;
    
    template<class Point>
    void operator()(quad_to_t, Point const& pt1, Point const& pt2) const;
    
    template<class Point>
    void operator()(cubic_to_t, Point const& pt1, Point const& pt2, Point const& pt3) const;
    
    void operator()(end_line_t) const;
    
    void operator()(end_poly_t) const;
};
```

[TODO]