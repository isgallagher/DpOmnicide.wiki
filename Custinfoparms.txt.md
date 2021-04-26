A script file that defines a custom surfaceparms to be used with '''surfaceparm''' keyword in materials.

This file should be created in Gamedir/basepath/scripts

Syntax of custinfoparms.txt:

 <font color=green>// Contentflags</font>
 {
     surfaceparmname integer
     surfaceparmname2 integer
     ...
     surfaceparmnameX integer
 }
 <font color=green>// Surfaceflags</font>
 {
     surfaceparmname integer
     surfaceparmname2 integer
     ...
     surfaceparmnameX integer
 }

Integer are HEX values in 0x00000000 format representing surfaceflags and contentflags to be assigned with corresponding custom surfaceparm.

=== Limits ===
* Stock Q3map2 allows max 64 custom surfaceparms
* Blood Omnicide Q3map2 allows max 1024 custom surfaceparms
* Darkplaces engine allows max 256 custom surfaceparms

== See also ==
* [[Darkplaces material system]]

[[Category:Darkplaces engine]]
{{finished}}
