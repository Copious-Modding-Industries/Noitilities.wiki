### **Vec2**
* The Vec2 Module allows users to manipulate and work with 2 dimensional vectors with ease, which are frequently used in noita's 2D world environment. The Module provides a *Vec2 class*, which can be used to perform many operations on 2D vectors. It also provides easy creation of Vec2 tables, from angle and distance values or x and y values.
In the context of this example, and when working with vectors as a whole, any single dimensional number (such as `2`, `6`, `-5`, `3`) is a scalar, while multiple dimensional numbers (such as `2,5`; `8,3`; `7,0`) are vectors.

    | Method            | Use                       | Description                                                                          |
    | ----------------- | ------------------------- | ------------------------------------------------------------------------------------ |
    | New               | `vec2.new(x, y)`          | Returns a new vector from 2 scalars                                                  |
    | Add               | `vec2 + vec2`             | Returns vector `a` plus vector `b`                                                   |
    | Sub               | `vec2 - vec2`             | Returns vector `a` minus vector `b`                                                  |
    | Mul               | `vec2 * scalar`           | Returns the vector cross product of vector `a` and `b`                               |
    | Div               | `vec2 / vec2`             | Returns vector `a` divided by vector `b`                                             |
    | DotProduct        | `vec2 * vec2`             | Returns the scalar dot product of vector `a` and `b`                                 |
    | Abs               | `vec2:Abs()`              | Returns the absolute vector `a`                                                      |
    | Magnitude         | `vec2:Magnitude()`        | Returns the scalar length of vector `a`                                              |
    | MagnitudeSquared  | `vec2:MagnitudeSquared()` | Returns the scalar length of vector `a` before being square rooted (more performant) |
    | Normalize         | `vec2:Normalize()`        | Returns the unit vector of vector `a` normalized                                     |
    | Equals comparison | `vec2 == vec2`            | Returns `true` if vectors `a` and `b` are identical                                  |
    | Tostring          | `tostring(vec2)`          | Returns the vector formatted as `'(x, y)'`                                           |
    | Call              | `vec2(x, y)`              | Returns a new vector from 2 scalars                                                  |
    | Unary sub         | `-vec2`                   | returns the vector flipped 180 degrees                                               |

```lua
    -- Load the module
    dofile_once("mods/YOURMODNAME/Noitilities/NT_ModuleLoader.lua").DofileModules({"Vec2"})

    -- Get entity coordinates
    local entity_id = GetUpdatedEntityID()
    local x, y = EntityGetTransform(entity_id)

    -- Create a Vec2 using the coordinates
    local position = Vec2:NewFromCoords(x, y)
    -- Will output the values of 'x, y'
    print(position)

    -- Create a vec2 using a distance and an angle in degrees
    local target = Vec2:NewFromDeg(25, 30)
    -- Will output the values of '27.18, 12.67'
    print(target)

    -- Create a vec2 using a distance and an angle in radians
    local offset = Vec2:NewFromRad(50, math.pi/4)
    -- Will output the values '0.5, 0.6'
    print(offset)

    -- Add Vectors
    local target_final_add = target + offset
    -- Will output the values '57.006, 47.855'
    print(target_final_add)

    -- Multiply Vector with a Scalar
    local target_final_msc = target * 2
    -- Will output the values '43.302, 25'
    print(target_final_msc)
```

***

