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

Sphere:

```
float sphere(in vec3 pos, in float r, in vec3 ro, in vec3 rd)
{
    ro -= pos;
    float b = 2.0*dot(ro, rd);
    float c = dot(ro, ro) - r*r;
    float h = b*b - 4.0*c;
    if (h<0.0) return -1.0;
    float t = (-b - sqrt(h))/2.0;
    return t;
}
```

Horizontal plane:

```
float horizontal_plane(in float height, in vec3 ro, in vec3 rd)
{
	return -(ro.y - height)/rd.y;   
}
```

Random number from 2D coordinates:

```
float rand(vec2 co)
{
  	return fract(sin(dot(co.xy ,vec2(12.9898,78.233))) * 43758.5453);
}
```

Random direction from 2D coordinates:

```
vec3 rand_dir(vec2 p)
{
    return normalize(vec3(rand(p)-0.5, rand(p + vec2(1.0))-0.5, rand(p + vec2(2.0))-0.5));
}
```