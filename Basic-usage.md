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

```graphpaper
xMin: -10
xMax: 10
sampleCount: 1000
functions: x^2
```

- Multiple functions

```graphpaper
xMin: -10
xMax: 10
sampleCount: 1000
functions:
  - name: f
    def: cos(x)
  - name: g
    def: sin(x)
```