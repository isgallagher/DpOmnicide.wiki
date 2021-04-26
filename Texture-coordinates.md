{{need screenshot}}
Texture coordinates is a part of 3D model data, storing information which is used to map texture on geometry. 

=== UV map ===

UV map is array of vertices. Each model triangle have a three corresponding vertices on UV map, storing texture coordinates.

=== Normalization ===

Texture coordinates are normalized to the image size, so they are independent from texture resolution.

In Blood Omnicide, up left corner of texture is always (0, 0) and right bottom is (1, 1). A values greater than 1 or lesser than 0 causes texture to be repeated.

=== Usage ===

Texture coordinates are used on mesh models and [[Patch mesh | patch meshes]].

[[brush | Brushes]] dont use texture coordinates as an direct input, they are using special technique to generate texture coordinates called texture projection.

== See also ==
* [[Darkplaces material system]]

[[Category:Glossary]]
{{finished}}
__NOTOC__
