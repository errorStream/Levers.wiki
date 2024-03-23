# ArcDrawMode
*Enum*

Specifies how an arc is filled/stroked.

| Name   | Description           |
|--------|-----------------------|
| Center | Pie segment (default) |
| Open   | Semi-circle           |
| Chord  | Closed semi-circle    |
| Pie    | Closed pie segment    |

# ColorStop
*Struct*

Represents a color stop in a gradient.

## Properties
### Position
*float*

The position of the color stop in the gradient, ranging from 0 to 1.

### Color
*Color*

The color of the color stop.

## Constructors

- `ColorStop(float position, Color color)`

### Parameters
| Name     | Type  | Description                       | Default |
|----------|-------|-----------------------------------|---------|
| position | float | The value to assign to `Position` |         |
| color    | Color | The value to assign to `Color`    |         |

# Draw
*Static Class*

A collection of methods for drawing shapes and lines

## Properties
### TextureFill
*ITextureFill*

The texture settings to use when filling shapes

Defaults to `null`

### Fill
*Color*

The color to use when filling shapes

Defaults to `Color.white`

### Stroke
*Color*

The color to use when drawing lines

Defaults to `Color.clear`

### StrokeWeight
*float*

The width of lines

Defaults to 1.0

### AntiAliasing
*float*

The amount of anti-aliasing to use.

Defauls to 1.0

### CurvePrecision
*flaot*

How close together points should be when drawing curves.

Defaults to 0.5

## Static Methods
### Line
Draws a line from one point to another.

#### Overloads
- `void Line(float x1, float y1, float x2, float y2)`
- `void Line(Vector2 start, float x2, float y2)`
- `void Line(float x1, float y1, Vector2 end)`
- `void Line(Vector2 start, Vector2 end)`

#### Parameters
| Name  | Type    | Description                         | Default |
|-------|---------|-------------------------------------|---------|
| x1    | float   | X position of the start of the line |         |
| y1    | float   | Y position of the start of the line |         |
| x2    | float   | X position of the end of the line   |         |
| y2    | float   | Y position of the end of the line   |         |
| start | Vector2 | The start of the line               |         |
| end   | Vector2 | The end of the line                 |         |

### Circle
Draws a circle.

#### Overloads
- `void Circle(float x, float y, float diameter)`
- `void Circle(Vector2 center, float diameter)`

#### Parameters
| Name     | Type    | Description                            | Default |
|----------|---------|----------------------------------------|---------|
| x        | float   | X position of the center of the circle |         |
| y        | float   | Y position of the center of the circle |         |
| center   | Vector2 | The center of the circle               |         |
| diameter | float   | The diameter of the circle             |         |

### Ellipse
Draws an ellipse.

#### Overloads
- `void Ellipse(float x, float y, float width, float? height, int segments = 36)`
- `void Ellipse(Vector2 center, float width, float? height, int segments = 36)`
- `void Ellipse(Vector2 center, Vector2 size, int segments = 36)`
- `void Ellipse(float x, float y, Vector2 size, int segments = 36)`
- `void Ellipse(Rect bounds, int segments = 36)`

#### Parameters
| Name     | Type    | Description                                                                       | Default |
|----------|---------|-----------------------------------------------------------------------------------|---------|
| x        | float   | X position of the center of the ellipse                                           |         |
| y        | float   | Y position of the center of the ellipse                                           |         |
| center   | Vector2 | The center of the ellipse                                                         |         |
| width    | float   | The width of the ellipse                                                          |         |
| height   | float?  | The height of the ellipse                                                         | width   |
| size     | Vector2 | The idth and height of the ellipse                                                |         |
| segments | int     | Number of segments to use to draw the ellipse                                     | 36      |
| bounds   | Rect    | Bounds of the ellipse. Ellipse be as large as possible while fitting in this rect |         |

### Arc
Draws an arc.

#### Overloads
- `void Arc(float x, float y, float w, float h, float start, float stop, ArcDrawMode mode = default, int detail = 25)`
- `void Arc(Vector2 center, float w, float h, float start, float stop, ArcDrawMode mode = default, int detail = 25)`
- `void Arc(Vector2 center, Vector2 size, float start, float stop, ArcDrawMode mode = default, int detail = 25)`
- `void Arc(float x, float y, Vector2 size, float start, float stop, ArcDrawMode mode = default, int detail = 25)`
- `void Arc(Rect bounds, float start, float stop, ArcDrawMode mode = default, int detail = 25)`

#### Parameters
| Name   | Type        | Description                                                                    | Default            |
|--------|-------------|--------------------------------------------------------------------------------|--------------------|
| x      | float       | X position of the center of the arc                                            |                    |
| y      | float       | Y position of the center of the arc                                            |                    |
| center | Vector2     | The center of the arc                                                          |                    |
| w      | float       | The width of the arc                                                           |                    |
| h      | float       | The height of the arc                                                          |                    |
| size   | Vector2     | The width and height of the arc                                                |                    |
| start  | float       | The start angle of the arc in degrees                                          |                    |
| stop   | float       | The stop angle of the arc in degrees                                           |                    |
| mode   | ArcDrawMode | The draw mode of the arc                                                       | ArcDrawMode.Center |
| detail | int         | The number of segments to use to draw the arc                                  | 25                 |
| bounds | Rect        | Bounds of the arc. Arc will be as large as possible while fitting in this rect |                    |

### Rect
Draws a rectangle.

May have rounded corners.

#### Overloads
- Draws a rectangle.
  - `void Rect(float x, float y, float w, float? h = null, float tl = 0, float tr = 0, float br = 0, float bl = 0, int detail = 8)`
  - `void Rect(Vector2 position, float w, float? h = null, float tl = 0, float tr = 0, float br = 0, float bl = 0, int detail = 8)`
  - `void Rect(float x, float y, Vector2 size, float tl = 0, float tr = 0, float br = 0, float bl = 0, int detail = 8)`
  - `void Rect(Vector2 position, Vector2 size, float tl = 0, float tr = 0, float br = 0, float bl = 0, int detail = 8)`
  - `void Rect(Rect bounds, float tl = 0, float tr = 0, float br = 0, float bl = 0, int detail = 8)`
- Draws a rectangle with rounded corners.
  - `void Rect(float x, float y, float w, float h, float cornerRadius, int detail = 8)`
  - `void Rect(Vector2 position, float w, float h, float cornerRadius, int detail = 8)`
  - `void Rect(float x, float y, Vector2 size, float cornerRadius, int detail = 8)`
  - `void Rect(Vector2 position, Vector2 size, float cornerRadius, int detail = 8)`
  - `void Rect(Rect bounds, float cornerRadius, int detail = 8)`

#### Parameters
| Name         | Type    | Description                                                                                | Default |
|--------------|---------|--------------------------------------------------------------------------------------------|---------|
| x            | float   | X position of the top-left corner of the rectangle                                         |         |
| y            | float   | Y position of the top-left corner of the rectangle                                         |         |
| position     | Vector2 | The position of the top-left corner of the rectangle                                       |         |
| w            | float   | The width of the rectangle                                                                 |         |
| h            | float?  | The height of the rectangle                                                                | w       |
| size         | Vector2 | The width and height of the rectangle                                                      |         |
| tl           | float   | The radius of the top-left corner of the rectangle                                         | 0       |
| tr           | float   | The radius of the top-right corner of the rectangle                                        | 0       |
| br           | float   | The radius of the bottom-right corner of the rectangle                                     | 0       |
| bl           | float   | The radius of the bottom-left corner of the rectangle                                      | 0       |
| cornerRadius | float   | The radius of all corners of the rectangle                                                 |         |
| detail       | int     | The number of segments to use to draw the rectangle corners                                | 8       |
| bounds       | Rect    | Bounds of the rectangle. Rectangle will be as large as possible while fitting in this rect |         |


### Star
Draws a star.

#### Overloads
- `void Star(float x, float y, float innerRadius, float outerRadius, int points, float rotation = 0f)`
- `void Star(Vector2 center, float innerRadius, float outerRadius, int points, float rotation = 0f)`
- `void Star(float x, float y, IReadOnlyList<float> radii, float rotation = 0f)`
- `void Star(Vector2 center, IReadOnlyList<float> radii, float rotation = 0f)`

#### Parameters
| Name        | Type                 | Description                                  | Default |
|-------------|----------------------|----------------------------------------------|---------|
| x           | float                | X position of the center of the star         |         |
| y           | float                | Y position of the center of the star         |         |
| center      | Vector2              | The center of the star                       |         |
| innerRadius | float                | The inner radius of the star                 |         |
| outerRadius | float                | The outer radius of the star                 |         |
| radii       | IReadOnlyList<float> | List of radii for the star's points and dips |         |
| points      | int                  | The number of points of the star             |         |
| rotation    | float                | The rotation of the star in degrees          | 0       |

### Bezier
Draws a bezier curve.

#### Overloads
- Draws a cubic bezier curve.
  - `void Bezier(Vector2 p1, Vector2 c1, Vector2 c2, Vector2 p2)`
  - `void Bezier(float x1, float y1, float cx1, float cy1, float cx2, float cy2, float x2, float y2)`
- Draws a quadratic bezier curve.
  - `void Bezier(Vector2 p1, Vector2 c, Vector2 p2)`
  - `void Bezier(float x1, float y1, float cx, float cy, float x2, float y2)`
  
#### Parameters
| Name | Type    | Description                                              | Default |
|------|---------|----------------------------------------------------------|---------|
| p1   | Vector2 | The start point of the curve                             |         |
| c1   | Vector2 | The start control point of the cubic curve               |         |
| c2   | Vector2 | The end control point of the cubic curve                 |         |
| p2   | Vector2 | The end point of the curve                               |         |
| x1   | float   | X position of the start point                            |         |
| y1   | float   | Y position of the start point                            |         |
| cx1  | float   | X position of the start control point of the cubic curve |         |
| cy1  | float   | Y position of the start control point of the cubic curve |         |
| cx2  | float   | X position of the end control point of the cubic curve   |         |
| cy2  | float   | Y position of the end control point of the cubic curve   |         |
| x2   | float   | X position of the end point                              |         |
| y2   | float   | Y position of the end point                              |         |
| c    | Vector2 | The control point of the quadratic curve                 |         |

### BSpline
Draws a B-Spline curve.

#### Overloads
- `void BSpline(IReadOnlyList<Vector2> controlPoints, int detail = 20)`

#### Parameters
| Name          | Type                   | Description                                     | Default |
|---------------|------------------------|-------------------------------------------------|---------|
| controlPoints | IReadOnlyList<Vector2> | The control points of the B-Spline curve        |         |
| detail        | int                    | The number of segments to use to draw the curve | 20      |

### Arrowhead
Draws an arrow head.

#### Overloads
- `void Arrowhead(Vector2 start, Vector2 end, float widthRatio = 1)`
- `void Arrowhead(float startX, float startY, float endX, float endY, float widthRatio = 1)`
- `void Arrowhead(Vector2 start, float endX, float endY, float widthRatio = 1)`
- `void Arrowhead(float startX, float startY, Vector2 end, float widthRatio = 1)`

#### Parameters
| Name       | Type    | Description                                                   | Default |
|------------|---------|---------------------------------------------------------------|---------|
| start      | Vector2 | The start point of the arrow head                             |         |
| end        | Vector2 | The end point of the arrow head                               |         |
| startX     | float   | X position of the start point                                 |         |
| startY     | float   | Y position of the start point                                 |         |
| endX       | float   | X position of the end point                                   |         |
| endY       | float   | Y position of the end point                                   |         |
| widthRatio | float   | Width of the arrow head as a ratio of the length of the arrow | 1       |

### Path
Draws a path.

#### Overloads
- `void Path(Path2D path)`

#### Parameters
| Name | Type   | Description      | Default |
|------|--------|------------------|---------|
| path | Path2D | The path to draw |         |

### PushState
Push a new rendering state onto the stack, reseting the state to the default.

#### Overloads
- `void PushState()`

### PopState

Pop the current rendering state from the stack, restoring the previous state.

#### Overloads
- `void PopState()`



# LinearGradient
*Class*

A linear gradient texture fill

Inherits from `ITextureFill`

## Constructors

- `LinearGradient(IReadOnlyList<ColorStop> stops, Vector2 size, int detail = 128)`

### Parameters
| Name   | Type                     | Description                     | Default |
|--------|--------------------------|---------------------------------|---------|
| stops  | IReadOnlyList<ColorStop> | The color stops of the gradient |         |
| size   | Vector2                  | The size of the gradient        |         |
| detail | int                      | The resolution of the gradient  | 128     |

# RadialGradient
*Class*

A radial gradient texture fill

Inherits from `ITextureFill`

## Constructors

- `RadialGradient(IReadOnlyList<ColorStop> stops, Vector2 size, int detail = 128)`

### Parameters
| Name   | Type                     | Description                     | Default |
|--------|--------------------------|---------------------------------|---------|
| stops  | IReadOnlyList<ColorStop> | The color stops of the gradient |         |
| size   | Vector2                  | The size of the gradient        |         |
| detail | int                      | The resolution of the gradient  | 128     |

# ITextureFill
*Interface*

Settings for how a texture should be used to fill a shape

## Properties

### Texture
*Texture2D*

The texture to use

### Size
*Vector2*

The size of the texture

### Center
*Vector2*

Where the center of the texture should be in space

### Scale
*Vector2*

The scale of the texture

### Rotation
*float*

The rotation of the texture in degrees

# Image
*Class*

An image based texture fill

Inherits from `ITextureFill`

## Constructors
- `Image(Texture2D texture)`

### Parameters
| Name    | Type      | Description        | Default |
|---------|-----------|--------------------|---------|
| texture | Texture2D | The texture to use |         |

# Path2D
*Class*

A 2D path which defines a drawable shape or line.

## Constructors
- Constructs a new empty path.
  - `Path2D()`
- Constructs a new path with a single start point.
  - `Path2D(Vector2 start)`
  
### Parameters
| Name  | Type    | Description     | Default |
|-------|---------|-----------------|---------|
| start | Vector2 | The start point |         |

## Methods
### MoveTo
Set the start point of this path and clear any existing points.

#### Overloads
- `void MoveTo(Vector2 position)`

#### Parameters
| Name     | Type    | Description     | Default |
|----------|---------|-----------------|---------|
| position | Vector2 | The start point |         |

### LineTo
Add a point to the path and connect it to the previous with a straight line.

#### Overloads
- `void LineTo(Vector2 position)`

#### Parameters
| Name     | Type    | Description | Default |
|----------|---------|-------------|---------|
| position | Vector2 | The point   |         |

### BezierCurveTo
Add a point to the path and connect it to the previous with a cubic bezier curve.

#### Overloads
- `void BezierCurveTo(Vector2 controlPoint1, Vector2 controlPoint2, Vector2 position)`

#### Parameters
| Name          | Type    | Description                          | Default |
|---------------|---------|--------------------------------------|---------|
| controlPoint1 | Vector2 | The start control point of the curve |         |
| controlPoint2 | Vector2 | The end control point of the curve   |         |
| position      | Vector2 | The end point of the curve           |         |

### QuadraticCurveTo
Add a point to the path and connect it to the previous with a quadratic bezier curve.

#### Overloads
- `void QuadraticCurveTo(Vector2 controlPoint, Vector2 position)`

#### Parameters
| Name         | Type    | Description                          | Default |
|--------------|---------|--------------------------------------|---------|
| controlPoint | Vector2 | The control point of the curve       |         |
| position     | Vector2 | The end point of the curve           |         |

### ArcTo
Add an arc to the end of this path.

#### Overloads
- `void ArcTo(Vector2 tangent1, Vector2 tangent2, float radius)`

#### Parameters
| Name     | Type    | Description                                 | Default |
|----------|---------|---------------------------------------------|---------|
| tangent1 | Vector2 | The tangent of the curve at the start point |         |
| tangent2 | Vector2 | The tangent of the curve at the end point   |         |
| radius   | float   | The radius of the curve                     |         |

### Close
Add a line which connect the last point to the first point of the path if they are not already on the same point.

#### Overloads
- `void Close()`

### Clear
Remove all points from this path.

#### Overloads
- `void Clear()`

