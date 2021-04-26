[[File:Lightmap_vs_vertexlight.jpg|right|thumb|500px|Lightmaps (on the left) in comparison with vertex-based lighting]]
Vertex-based lighting is technique to sample light at surface vertices and apply [http://en.wikipedia.org/wiki/Gouraud_shading Gouraud shading] during rendering.

Vertex lighting is most simple and fast lighting, it is used to store only low frequency data and will look bad at complex objects.

In Darkplaces engine, vertex lighting are part of map static lighting and being calculated each time map is compiled.

== Usage of vertex lighting ==
{| cellspacing=0 cellpadding=2 width=500
| width:50% align=right | Small objects:
| width:50% | <font color=green>OK</font>
|-
| align=right | Foliage (grass, mushrooms etc.): 
| <font color=green>OK</font>
|-
| align=right | [[BModel | Brush models]]: 
|<font color=orange>Use with care, artifacts may occur</font>
|-
| align=right | Whole map:
| <font color=red>lots of artifacts</font>
|-
| align=right | Terrain: 
| <font color=red>lack of shadows</font>
|-
| align=right | [[Radiant/Glossary | Point entities]]:
| <font color=red>not applicable</font>
|}

== Console variables ==
{{cvar|mod_q3bsp_nolightmaps|do not load lightmaps in [[Q3BSP]] maps, saves some memory but looks ugly}}

==See also==
* [[Darkplaces lighting]]
* [[Lightmap]]
* [[Lightgrid]]

[[Category:Darkplaces engine]]
[[Category:Glossary]]
[[Category:Lighting]]
{{finished}}
__NOTOC__
