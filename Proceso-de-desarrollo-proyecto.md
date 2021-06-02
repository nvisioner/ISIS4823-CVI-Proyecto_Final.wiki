Proyecto final de la clase de Computacion Visual Interactiva. Este proyecto se realizo utilizando opengl con golang. Se busco crear una escena de una casa vieja que se va detereorando con paso del tiempo. La casa, silla, oso y pala son modelos cargados con la libreria de modelos assimp y su respectivo wrapper para golang (Fork de Adi146).

En este proyecto se trabajo bajo un modo de cooperacion continua atravez de una plataforma virtual de llamadas.

## Carga de modelos

![Modelos 1](https://cdn.discordapp.com/attachments/509034068713668608/849467592325595186/unknown.png)
![Modelo 2](https://media.discordapp.net/attachments/509034068713668608/849467751776649276/unknown.png?width=1152&height=676)


Para cargar modelos se utiliza el wraper para golang de assimp. assimp es una libreria que se encarga de cargar de manera uniforme distintos formatos de modelos como obj, 3ds y fbx, entre otros. De esta manera se extrae la informacion necesaria para generar un objeto en gpu, se hace bind de los buffers de los distintos meshes para dibujar, las respectivas texturas, el normal mapping. Un mesh equivale a cualquier apartado de un modelo que se cargue como un "Submodelo".

Para optimizar el cargado de los modelos. la primera vez que se carga un modelo, se lo exporta en formato .gob asi la siguiente vez se carga la informacion de este formato binario.

Adicionalmente Assimp se encarga de generar los sub espacios tangenciales para el efecto de bump mapping con las luces de phong.

Para esto se crea un shader el cual se encarga de manejar todo lo que es el tratamiento de las multiples luces, ademas de calcular la matriz de tangentes y normales para posicionar de manera correcto los colores con el bump mapping



```GLSL
...
uniform sampler2D texture_diffuse1;
uniform sampler2D texture_normal1;
uniform PointLight pointLights[NR_POINT_LIGHTS];
...
```
```GLSL
...
uniform sampler2D texture_diffuse1;
uniform sampler2D texture_normal1;
uniform PointLight pointLights[NR_POINT_LIGHTS];
...
```

## Animacion de textura/envejecimiento
![Cambio procedural en textura](https://media.discordapp.net/attachments/509034068713668608/849467987139493918/unknown.png?width=1152&height=676)
![Texturas 2](https://media.discordapp.net/attachments/509034068713668608/849468083064406046/unknown.png?width=1152&height=676)
Se utiliza una funcion de ruido que genera un mapa de ruido en escalas de grises. Se define el tiempo que durara hasta envejecer de la misma forma en la que se hizo animaciones con tiempo en una etapa aterior del curso solo que esta vez aplicandolo con el fragment shader.

```GLSL
...
precision mediump int;
precision mediump float;

vec4 mod289(vec4 x)
{
  return x - floor(x * (1.0 / 289.0)) * 289.0;
}

vec4 permute(vec4 x)
{
  return mod289(((x*34.0)+1.0)*x);
}

vec4 taylorInvSqrt(vec4 r)
{
  return 1.79284291400159 - 0.85373472095314 * r;
}

vec2 fade(vec2 t) {
  return t*t*t*(t*(t*6.0-15.0)+10.0);
}

// Classic Perlin noise, periodic variant
float pnoise(vec2 P, vec2 rep)
{
  vec4 Pi = floor(P.xyxy) + vec4(0.0, 0.0, 1.0, 1.0);
  vec4 Pf = fract(P.xyxy) - vec4(0.0, 0.0, 1.0, 1.0);
  Pi = mod(Pi, rep.xyxy); // To create noise with explicit period
  Pi = mod289(Pi);        // To avoid truncation effects in permutation
  vec4 ix = Pi.xzxz;
  vec4 iy = Pi.yyww;
  vec4 fx = Pf.xzxz;
  vec4 fy = Pf.yyww;

  vec4 i = permute(permute(ix) + iy);

  vec4 gx = fract(i * (1.0 / 41.0)) * 2.0 - 1.0 ;
  vec4 gy = abs(gx) - 0.5 ;
  vec4 tx = floor(gx + 0.5);
  gx = gx - tx;

  vec2 g00 = vec2(gx.x,gy.x);
  vec2 g10 = vec2(gx.y,gy.y);
  vec2 g01 = vec2(gx.z,gy.z);
  vec2 g11 = vec2(gx.w,gy.w);

  vec4 norm = taylorInvSqrt(vec4(dot(g00, g00), dot(g01, g01), dot(g10, g10), dot(g11, g11)));
  g00 *= norm.x;
  g01 *= norm.y;
  g10 *= norm.z;
  g11 *= norm.w;

  float n00 = dot(g00, vec2(fx.x, fy.x));
  float n10 = dot(g10, vec2(fx.y, fy.y));
  float n01 = dot(g01, vec2(fx.z, fy.z));
  float n11 = dot(g11, vec2(fx.w, fy.w));

  vec2 fade_xy = fade(Pf.xy);
  vec2 n_x = mix(vec2(n00, n01), vec2(n10, n11), fade_xy.x);
  float n_xy = mix(n_x.x, n_x.y, fade_xy.y);
  return 2.3 * n_xy;
}

vec4 noise(vec2 tex_coords, float u_Scale, float u_S_factor, float u_T_factor) {

  float percent = ((1.0 + pnoise(u_Scale * tex_coords, vec2(u_S_factor, u_T_factor))) / 2.0);

  return vec4(percent, percent, percent, 1.0);
}
...
```
Para generar el efecto de envejecimiento con madera seca, se utiliza la funcion ya mencionada de ruido junto a la funcion mix al escribir el color en el fragment shader para crear el color del efecto.
``` GLSL
FragColor =  mix(texture(texture_diffuse1, TexCoord) , noise(TexCoord,scale,0,0)*vec4(0.52, 0.69, 0.43, 1.0), w*0.3) * vec4(result, 1.0);
```
Este efecto se basa en el tiempo transcurrido que se envia como uniform location desde cpu

