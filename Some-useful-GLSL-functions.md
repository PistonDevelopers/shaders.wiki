2D grid:

```
bool grid(vec2 uv)
{
    return fract(uv.x) > 0.5 ^^ fract(uv.y) > 0.5;
}
```

Circle:

```
bool circle(vec2 pos, float rad, vec2 uv)
{
    return dot(uv - pos, uv - pos) < rad * rad;
}
```

Smooth circle:

```
float smooth_circle(float sm, vec2 pos, float rad, vec2 uv)
{
    return 1.0 - smoothstep(rad * rad - sm, rad * rad, dot(uv - pos, uv - pos));
}
```

Convert boolean to float:

```
float b2f(bool a)
{
    if(a) {return 1.0;} else {return 0.0;}
}
```