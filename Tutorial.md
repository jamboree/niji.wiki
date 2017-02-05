## Basics

Before we show you some code, there're some important things that need to clarify:

### Path

Path is more than a collection of points, it's a series of commands.
Path commands are listed below:

| Command    | Description            |
|:-----------|:-----------------------|
| move_to    | move to some point     |
| line_to    | line to some point     |
| quad_to    | quadratic bezier curve |
| cubic_to   | cubic bezier curve     |
| end_open   | cut the path           |
| end_closed | close the path         |

A path that starts with `move_to` and ends with either `end_open` or `end_closed` is said to be complete, otherwise it's incomplete. Incomplete paths should only be used when composing a path.

A path may contain subpaths, an indivisible path is called a "figure". A figure is either open or closed, an open figure is known as line-segments. Note that a closed figure is not the same as an open figure which has its last point and first point coincident.

### Winding

A closed figure could be either clockwise(CW) or counter-clockwise(CCW). In niji, we use CCW as the normal direction, and CW as the inverse, that is, a positive polygon should appear in CCW, and a hole should appear in CW.

Winding is undefined for open figures or figures that have self-intersections.

### Coordinate

Niji uses [Cartesian coordinate system](http://en.wikipedia.org/wiki/Cartesian_coordinate_system), it's irrelevant to what the coordinate system your rendering backend really uses. When we say CCW, we mean it's CCW in Cartesian coordinate, not what it really appears on your screen, if the device coordinate is up-side-down, then a CCW path will appear CW to you but it's still considered CCW in niji.

## How to read the code

Throughout this tutorial, the following is assumed to be used:

```c++
using namespace niji;
```

For demonstration, a simple SVG canvas is provided in the [example](/jamboree/niji/tree/master/example), but bear in mind that it's not part of this library.

```c++
svg::canvas canvas(file, 1000, 1000); // a 1000 x 1000 canvas
canvas.stroke({1, svg::rgb()}); // black stroke with width 1
```
## Let's draw something
Predefined graphic objects are located under [`niji/graphic/`](/jamboree/niji/tree/master/include/niji/graphic), and they are class templates parameterized with the coordinate type, for example, to draw a `round_rect`, you include

```c++
#include <niji/graphic/rect.hpp>
```

which defines both `round_rect` and `bevel_rect`, then you write

```c++
// draw a 100 x 100 round_rect with radius 10
canvas.draw(round_rect<double>({0, 0, 100, 100}, 10));
```

A `round_rect` will then be drawn. You can also define your custom graphic objects, but we'll come to that later.

## Use geometries

Anything that models 1D or 2D geometry concepts defined by [Boost.Geometry](http://www.boost.org/doc/libs/release/libs/geometry/doc/html/index.html) is also a valid niji path, all you need to do is to include the corresponding headers, which are located under [`niji/geometry/`](/jamboree/niji/tree/master/include/niji/geometry), for example, to draw a box:

```c++
#include <niji/geometry/box.hpp> // box as path
#include <niji/support/box.hpp> // our box model
...
canvas.draw(box<ipoint>{0, 0, 800, 600});
```

You can use your own box type as long as it's adapted to Boost.Geometry.

## Use a path

Graphic objects and geometries let you draw some fixed shapes easily, but more often, you'll need to define your paths dynamically. `path` is the standard container for the exact purpose. To use it, include:

```c++
#include <niji/path.hpp>
```

It's templated with the point type, to instantiate a path:

```c++
path<dpoint> p;
```

`dpoint` is just a point type with `double` coordinate defined by niji, you can use your own point type as long as it's adapted to Boost.Geometry.

We can join points or curves to a path:

```c++
p.join({0, 0}); // join a point
p.join_sequence({{1, 2}, {3, 4}, {5, 6}}); // join a sequence of points
p.join_quad({100, 40}, {150, 60}, {180, 30}); // join a quad curve
p.join_cubic({10, 10}, {30, 60}, {70, 0}, {100, 40}); // join a cubic curve
```

To end a figure, call either:

```c++
p.cut(); // end an open figure
p.close(); // end a closed figure
```

If neither `cut` nor `close` is called for the last figure, it's considered open.

You can traverse the figures in a path:
```c++
for (auto const& figure : p.figures())
{
    // each figure is an indivisible path
}
```

In contrast to many graphic libraries, we don't provide operations such as `move_to` and `line_to` in the interface of path, instead, you just join the points you need in a way more like using STL containers, this allows efficient path manipulation.

You can even add another path:

```c++
p.add(ellipse<double>({}, 50)); // add a circle
```

## Use views

An interesting feature in niji is that you can apply views to a path, like the way people use adaptors in Boost.Range. Views reside in [`niji/view/`](/jamboree/niji/tree/master/include/niji/view), for example, to draw a dashed path:

```c++
#include <niji/view/dash.hpp>
...
canvas.draw(path | views::dash<double>({6, 2}));
```

Views are pipeable, you can do `path | view1 | view2 | ...` as many as you want. You can define your own views as well, you'll see that later.

## Under the hood

How does `canvas` know how to draw an arbitrary path, does it have to implement all `draw(ellipse)`, `draw(box)`, `draw(path)`, etc...? Of course not! While it's the approach taken by the traditional graphics libraries which only support a limited set of graphics, providing functions like `drawCircle`, `drawRect`, `drawPath`, etc..., which are, unfortunately, not extensible/composable. If you want to draw an arbitrary path, the only way you can do with these libs is to call the path commands directly (e.g. `moveTo`, `lineTo`, etc...), or form a path object. Strictly speaking, you can write a helper function such as `drawXXX` which calls the path commands to extend the basic graphics set, but still, that won't be composable.

Niji is designed to be highly extensible, composable and reusable, so `canvas` doesn't have to know how to draw the paths at all, the paths know how to draw themselves. There're 2 important things behind the scene for the mechanism to work: `render` and `sink`.

In STL, people use iterators, while in niji, we use visitors: `render` drives the visitor, and `sink` is the visitor that handles the path commands. To use general path iteration API, include:

```c++
#include <niji/render.hpp>
```

which provides both `render` and `inverse_render`.

As an example, you can look into the implementation of `canvas::draw`, it's so simple that I can quote the full code here:

```c++
template<class Path>
void draw(Path const& path)
{
    out << "<path d=\"";
    render(path, basic_svg_sink<Ostream>(out));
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
    void render(Sink& sink) const;
    
    // [optional]
    template<class Sink>
    void inverse_render(Sink& sink) const;
};
```

* A member typedef `point_type` is required, which is the point type that the path passes to the sink.
* A member function `render` is required, which instructs `sink` how to draw the path.
* A member function `inverse_render` is optional, which is for inverse iteration. By inverse, it only requires closed figures to appear in inverse direction, that is, CCW to CW and vice versa. If not provided, the default implementation which resorts to `niji::path` will be used.

For example, let's implement an `arrow` path:

```c++
template<class T>
struct arrow
{
    using point_type = niji::point<T>;
    
    T r;
    
    explicit arrow(T r) : r(r) {}
    
    template<class Sink>
    void render(Sink& sink) const
    {
        using namespace niji::command;
        sink(move_to, point_type{});
        sink(line_to, point_type{-r, -r});
        sink(line_to, point_type{2 * r, 0});
        sink(line_to, point_type{-r, r});
        sink(end_closed);
    }
};
```

Straight forward, isn't it? Now you can use `arrow<double>(3.5)` to generate an arrow.

With the help of `make_generator`, you can define a path in an even simpler way:
```
#include <niji/make/generator.hpp>
```
The `make_generator` accepts a functor with either one of the signatures below:
```c++
void(Sink&, BoolConstant inverse);
void(Sink&);
```
If you want to handle the path orientation, use the form that takes a `BoolConstant` (i.e. `std::true_type`/`std::false_type`), it tells you whether the path should be rendered inverse.

The above example could be rewritten as below:
```c++
template<class T>
auto arrow(T r)
{
    using namespace niji;
    return make_generator([=](auto& sink)
    {
        // same as in `render` above...
    });
}
```
This approach is suitable for defining ad hoc paths.

## Implement a view

Defining a view is similar to defining a path, with an additional `Path` parameter in the front:

```c++
struct View : view<View>
{
    // [optional]
    template<class Path>
    using point_type = /*...*/;
        
    template<class Path, class Sink>
    void render(Path const& path, Sink& sink) const;
    
    // [optional]
    template<class Path, class Sink>
    void inverse_render(Path const& path, Sink& sink) const;
};
```

* A member template alias `point_type` is optional, default is the point type of `Path`.
* A member function `render` is required.
* A member function `inverse_render` is optional.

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
    
    void operator()(end_open_t) const;
    
    void operator()(end_closed_t) const;
};
```

Now that you know how to define a view and a sink, let's implement a skeleton_view, which turns curves into the corresponding control-point segments.

```c++
struct skeleton_view : niji::view<skeleton_view>
{
    template<class Sink>
    struct adaptor
    {
        Sink& sink;

        template<class Tag, class Point>
        void operator()(Tag tag, Point const& pt) const
        {
            sink(tag, pt);
        }
    
        template<class Point>
        void operator()(niji::quad_to_t, Point const& pt1, Point const& pt2) const
        {
            using namespace niji::command;
            sink(line_to, pt1);
            sink(line_to, pt2);
        }
    
        template<class Point>
        void operator()(niji::cubic_to_t, Point const& pt1, Point const& pt2, Point const& pt3) const
        {
            using namespace niji::command;
            sink(line_to, pt1);
            sink(line_to, pt2);
            sink(line_to, pt3);
        }
        
        template<class Tag>
        void operator()(Tag tag) const
        {
            sink(tag);
        }
    };
    
    template<class Path, class Sink>
    void render(Path const& path, Sink& sink) const
    {
        niji::render(path, adaptor<Sink>{sink});
    }

    template<class Path, class Sink>
    void inverse_render(Path const& path, Sink& sink) const
    {
        niji::inverse_render(path, adaptor<Sink>{sink});
    }
};

constexpr skeleton_view skeleton = {};
```

Usage:

```c++
canvas.draw(path | skeleton);
```

## Compose graphics

Sometimes you may need a graphic object that is made up of other graphics, for example, a donut is made up of an outer circle and an inner inverse circle. While you can define a custom path for that, niji provides a function `make_composite`, which makes the task much simpler:

```c++
#include <niji/make/composite.hpp>
...
template<class T>
auto donut(niji::point<T> const& pt, T o, T i)
{
    using namespace niji;
    
    return make_composite
    (
        ellipse<T>(pt, o)
      , ellipse<T>(pt, i) | views::inverse
    );
}
```

Usage:

```c++
canvas.draw(donut<double>({}, 50, 30));
```

However, the resultant path has some redundant data, that is, there're 2 same `pt`s and each ellipse internally holds `rx` and `ry` which are the same for a circle.

Another function, `make_lazy`, comes to rescue. Instead of returning the composite directly, we can return a lazy path that evaluates to the composite on use. Let's refine our implementation:

```c++
#include <niji/make/lazy.hpp>
...
template<class T>
auto donut(niji::point<T> const& pt, T o, T i)
{
    using namespace niji;
    
    return make_lazy([=]
    {
        return make_composite
        (
            ellipse<T>(pt, o)
          , ellipse<T>(pt, i) | views::inverse
        );
    });
}
```

The usage is the same as before, but the object is now smaller, with only the necessary data - `pt`, `o` and `i`.

## Type erase a path

Sometimes you have to store different paths somewhere for later processing, so you need a path container that can store any path. Of course, `path` can do the job, but the downside is that it expands the path so it may take much more space than the original path.

`any_path` is a lightweight, type-erased path that can store an arbitrary path with a certain point type, for instance:

```c++
#include <niji/any_path.hpp>
...
any_path<dpoint> any;
...
any = ellipse<double>({}, 100);
...
canvas.draw(any | views::stroke<double>(0.5));
```

Even though `any_path` is type-erased, you can still apply views to it.

There's another type-erased `path_ref`. Unlike `any_path`, it doesn't owns the underlying path, instead, it always holds a reference to the path.
This is particularly useful as parameters.

## Group paths

If you need to group paths together, you can use `group`:

```c++
#include <niji/group.hpp>
...
group<ellipse<double>> ellipses; // a group of ellipses
group<any_path<dpoint>> paths; // a group of any_paths
...
paths.add(ellipses | views::translate<double>(100, 0));
canvas.draw(paths | views::offset<double>(10));
```
