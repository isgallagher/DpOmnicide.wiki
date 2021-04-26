{{finished}}
{{grammar}}
[[File:3dsmaxaseimporter.png|thumb|300px|right|importer main window]]
3ds Max ASE import plugin was originally created by Christer Janson at Kinetix Development as part of 3D Studio Max SDK.

With several fixups and tweaks it can be compiled into a working ASE Import plugin.

Can import:
* Triangle, normal and UV data
* Object positions, rotation, pivot
* Position/rotation/scale controllers (animation)
* Material list
* Vertex colors
* Lights
* Cameras
* Shapes
* Helpers

Fixes by Pavel [VorteX] Timofeyev:
* Several code cleanups to make it work with Max 2012
* Can import Quake 3 material names by detecting "textures/", "models/", "particles/", "gfx/" (base path should be supplied)
* Fixed smoothing groups and U/V import

Bugs:
* Edges sometimes are not imported correctly
* Vertex morph animation is not supported

==Downloads==
* [https://github.com/paulvortex/MaxAseImporter GitHub repository]
* [http://omnicide.legacy-of-kain.ru/files/tools/aseimporter_1.00_max7.zip ASE Importer 1.0 for Max 7]
* [http://omnicide.legacy-of-kain.ru/files/tools/aseimporter_1.00_max2011_x86.zip ASE Importer 1.0 for Max 2011 x86 (untested)]
* [http://omnicide.legacy-of-kain.ru/files/tools/aseimporter_1.00_max2011_x64.zip ASE Importer 1.0 for Max 2011 x64 (untested)]
* [http://omnicide.legacy-of-kain.ru/files/tools/aseimporter_1.00_max2012_x86.zip ASE Importer 1.0 for Max 2012 x86]
* [http://omnicide.legacy-of-kain.ru/files/tools/aseimporter_1.00_max2012_x64.zip ASE Importer 1.0 for Max 2012 x64]

==See also==
* [[Darkplaces MD3 Exporter|Darkplaces MD3 Exporter]]
* [[MD3 Compiler|NPherno's MD3 Compiler]]
* [[3dsMax MD3 Importer|Chris Cookson's 3ds Max MD3 Importer]]

[[Category:Tools]]
[[Category:3ds Max]]
__NOTOC__
