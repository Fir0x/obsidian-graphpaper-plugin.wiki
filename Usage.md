# Basic usage
To create a plot, add a code block with the `graphpaper` specifier.

The language used for plot configuration is YAML. All these fields are required:

- `xMin`: Minimum x value for the function.
- `xMax`: Maximum x value for the function.
- `sampleCount`: Number of samples taken along the curve. In reality, one more
sample is taken in order to reach `xMax`.
- `functions`: The math functions to plot.

If you wan to define multiple functions, `functions` must be a list.
Each element must have a `name` and a `def` fields.

If you want to define only one function, you can just write it as the value of `functions`.

Examples:

- One function

```
xMin: -10
xMax: 10
sampleCount: 1000
functions: x^2
```

- Multiple functions

```
xMin: -10
xMax: 10
sampleCount: 1000
functions:
  - name: f
    def: cos(x)
  - name: g
    def: sin(x)
```

# Predefined functions

- `sqrt`
- `log`
- `cos`
- `acos`
- `sin`
- `asin`
- `tan`
- `atan`

# Constants

## Predefined constants

- `e`
- `pi`

## Custom constants

It is possible to define constants with names. The syntax is as follow:

```yaml
constants:
  - name: a
    value: 0
    range:
      min: -5
      max: 5
      step: 0.01
```

The `name` can be used in your function definition to use the constant. It cannot be a name used by a predefined constant.\
The `value` is the original value of the constant.

`range` is optional and can be used to have dynamic plots.
If `range` is defined, a slider will appear under the plot to control this constant.
The plot will update itself when a constant is updated by its slider.\
You can double-click on the slider to input a value from your keyboard.
However, the value will be rounded to be a multiple of `step`.

Example:

```
xMin: -10
xMax: 10
constants:
  - name: a
    value: 1
    range:
      min: -10
      max: 10
      step: 0.1
  - name: b
    value: 0
    range:
      min: -10
      max: 10
      step: 0.1
sampleCount: 1000
functions: a*x+b
```

# Options

Plot options can be configured using the `options` field:
```
xMin: -1
xMax: 1
sampleCount: 100
functions: x
options:
  [...]
```

Each options will describe its syntax relative to the `options` field.

**Every option and option parameter is optional.**

## View

The `view` options are used to configure the viewport:
```
options:
  view:
    [...]
```

### Axes

The `xAxis` and `yAxis` options are for configuring how the axes behave:
```options;
  view:
    xAxis:
      min: number
      max: number
      autoRange: boolean
      disableZoom: boolean
```

Both `xAxis` and `yAxis` have the same parameters. 

`min` and `max` set the minimum and maximum values of the axis when the plot starts to be displayed (i.e. the starting view).

`autoRange` will automatically adapt the minimum and maximum values of the axis to minimum and maximum values in the plot data for this axis.
As you cannot change the X range live, this has an effect only on the Y axis.

This behavior can be controlled in two ways:
- Setting `autoRange` to `false` will fully disable the behavior. The range is only evaluated once for the starting view.
- Using `min` and `max`. Setting them will block range evaluation for one or both sides of the axis.

`disableZoom` prevent zooming in or out on the axis. This means the axis will always display its starting range.