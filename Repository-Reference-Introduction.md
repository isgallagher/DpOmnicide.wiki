{{navigation title|}}
{{grammar checked|darth}}
Blood Omnicide repository stores all files needed for the development process. It contains game files, media, sourcecodes, useful tools and other helpful stuff that makes life easier when working on various aspects of the game. Blood Omnicide repository stores project at its very latest development state and all previous versions.

Before you start working with Blood Omnicide repository, be sure to learn how version control systems works and particulary [http://en.wikipedia.org/wiki/Apache_Subversion subversion].

==Getting a working copy==
This is actually first step on work with Blood Omnicide repository - get a working copy of the repository.

Install SVN client (for Windows [http://tortoisesvn.net/ TortoiseSVN] is recommended). For executing '''svn checkout''' command you only need to get repository address, password is not required.
{{Important|Make sure path to working copy folder is nice and doesn't contain non-latin characters and whitespaces:}}
 <font color=red>// Wrong</font>
 c:\Documents and Settings\Администратор\Desktop\Blood Omnicide Repository
 <font color=green>// Correct</font>
 c:\OmnicideSVN

Downloading full working copy takes about 4GB of bandwidth. Downloaded working copy takes about 10GB, make sure you have at least double of that as it will grow up with time.
{{Important|By default checkout will download all stuff of svn, including base game and optional DLC packages. In order to reduce download size you can exclude '''kain_dlc''' folder from being downloaded by pressing "Choose items..." button in "Checkout Depth" group of Checkout window. Also you can exclude "misc" and "devkit" folder if you only planning to test stuff. If you are updating SVN, you can set the checkout depth in "Update to Revision" menu.}}
{{Tip|Download can be stopped and resumed at any time}}

==Looking around==
Once download is completed, you will see:

<div style="border: 1px #999 dotted; padding: 8px; margin: 4px;vertical-align:bottom">
{|
| [[File:Icon folder.png|16px|alt=|link=]] 
| '''bin32'''
| game binaries for x86 platform
|-
| [[File:Icon folder.png|16px|alt=|link=]] 
| '''bin64'''
| game binaries for x64 platform
|-
| [[File:Icon folder.png|16px|alt=|link=]] 
| '''devkit'''
| game sourcecodes and tools
|-
| [[File:Icon folder.png|16px|alt=|link=]] 
| '''kain'''
| gamedir storing all of Blood Omnicide files (textures, maps, scripts etc.)
|-
| [[File:Icon folder.png|16px|alt=|link=]] 
| '''kain_make'''
| installation scripts and scripts to build release version of the game.
|-
| [[File:Icon folder.png|16px|alt=|link=]] 
| '''kain_dlc'''
| gamedir storing additional downloadable content.
|-
| [[File:Icon folder.png|16px|alt=|link=]] 
| '''mapeditor'''
| level editor
|-
| [[File:Icon folder.png|16px|alt=|link=]] 
| '''misc'''
| help files, icons, map shots etc.
|-
| [[File:Icon file.png|16px|alt=|link=]] 
| '''gpl.txt'''
| GNU GPL v2 license
|-
| [[File:Icon omnicide.png|16px|alt=|link=]] 
| '''launch.exe'''
| Blood Omnicide launcher
|-
| [[File:Icon omnicide.png|16px|alt=|link=]] 
| '''omnicide.exe'''
| Blood Omnicide game executable
|-
| [[File:Icon omnicide.png|16px|alt=|link=]] 
| '''omnicide-dev.exe'''
| Blood Omnicide development-only executable (has raised entity limits)
|}
</div>

{{navigation footer|Key Concepts}}
{{finished}}
