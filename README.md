# Braille Maker For Blender
Multi line Braille Indenter + Embosser

**Version 2.0 Update (December 2026): Now with an Embosser!**

Create professional braille for 3D printed objects. This Parametric Blender Geometry Nodes tool generates multi-line braille patterns optimized for accessibility, two ways:

 -  **Indenter**: cuts sockets for standard 2mm metal balls (the original tool)
 -  **Embosser**: NEW - prints raised braille dots right on the surface, sized to the braille spec (no balls needed)

Perfect for educators, makers, and accessibility professionals who need to add braille to 3D printed surfaces. Generate accurate Grade 1 braille with proper spacing for 2mm stainless steel or acrylic braille beads, or print the dots directly. No programming required - fully parametric Geometry Nodes setup.

Use Cases:

 -  Educational tactile maps or graphics
 -  Accessible signage prototypes
 -  Custom assistive devices
 -  Labeled containers and organizers
 -  Gaming accessibility mods

Keywords: Blender addon, braille generator, braille embosser, tactile graphics, 3D printing accessibility, geometry nodes, assistive technology, ADA signage, braille beads

Also available on Gumroad and Itch.io

https://sethgordon3.gumroad.com/l/braille-indenter

https://professordaytime.itch.io/braille-indenter

https://ko-fi.com/professordaytime


-------------------------------------------
What's New in Version 2.0
-------------------------------------------

 -  NEW Braille_Embossing node group: raised, domed braille dots
    sized to the braille spec (1.5 - 1.6 mm base, 0.6 - 0.9 mm tall).
    Great when you don't want to place metal balls.
 -  NEW Braille_Indent_Or_Emboss node group: one modifier that does both.
    Tick the Emboss checkbox to switch between indent and emboss.
    Indenter and Embosser dot settings are kept separate,
    and the spacing and text are shared.
 -  The indenter's default settings have now been tested
    by braille readers.
 -  The example file now has three examples:
    Braille Indent Example, Braille Emboss Example, and Both Example.
 -  Saved in Blender 5.1.1 (see Blender Version below).

Version 1.0 (Indenter only) is still in the GitHub commit history.


Grade 1 Braille Indent and Emboss Tool


You can, make copies of this blend file and start in it, but

You can also just keep this blend file somewhere safe and append 
the geometry nodes to whatever project you're working on.

-------------------------------------------
Blender Version
-------------------------------------------

Version 1.0 was created in Blender 4.4.3.
Version 2.0 was saved in Blender 5.1.1, so use Blender 5.1 or newer.
If you need an older Blender, grab Version 1.0 from the GitHub history.

-------------------------------------------
Append to Project
-------------------------------------------

Go to File > Append

Then Find this blend file "MultiLineBrailleIndenter.blend"

Go into Node Tree

Select one of these and Append:

    Braille_Indent_Or_Emboss   (both, switch with the Emboss checkbox)
    Braille_Indenting          (indent for 2mm balls only)
    Braille_Embossing          (raised dots only)

The helper node groups they need come along automatically.



-------------------------------------------
How to Use
-------------------------------------------

Once Appended, go to the Modifier Tab on the object you
want to add braille to

Add Modifier > Geometry Nodes

Click the Dropdown next to New and choose
Braille_Indent_Or_Emboss, Braille_Indenting, or Braille_Embossing

Tip: if you switch an existing modifier from one node group to another,
the old values can carry over. Check the Dot Settings afterwards.

-------------------------------------------
Parameters
-------------------------------------------

Position 
    Set the Z value to the Z height of the surface you want
    indented or embossed
    
Rotation
    You probably would rotate it on the Z axis the most

Emboss (Braille_Indent_Or_Emboss only)
    Off = Indent sockets for 2mm balls
    On  = Raised braille dots
    
Number of Lines
    Set for number of lines 1 - 10

Text
    This is Grade 1 Braille, I programmed 26 letters and 10 symbols
        ^ for Capital Letter symbol
        # for the braille number indicator 
        
    The other 8 symbols are
    ! ; : ' , . ? -

    I haven't tested the limit of text, 
    but the more text, the slower blender will run.

--- Indenter Dot Settings ---
    
Dot Diameter
    2.3 is the best/smallest fit for a 2mm metal ball
    that I found through testing
    
Indent Depth
    The braille should be between 0.6 and 0.9 mm off the surface.
    I found with Indent Depth set to 1.23 gives a 
    consistent 0.7 - 0.8 mm braille bumps

--- Embosser Dot Settings ---

Dot Base Diameter
    The width of each raised dot where it meets the surface.
    Spec range is 1.5 - 1.6 mm, default is 1.55

Dot Height
    How tall each dot sticks up off the surface.
    Spec range is 0.6 - 0.9 mm, default is 0.75

    The bottom half of each dot sits inside the surface,
    so make sure the surface is at least as thick as the Dot Height.

--- Spacing Settings ---
    
Dot Spacing
    These defaults have now been tested by braille readers.
    
    I have set the standard ranges as the min and max values
    for all of the spacing parameters
    
Cell Spacing
    I feel like all of the spacing parameters should be adjusted
    if any of them are adjusted
    
Line Spacing
    Range is 10.0 - 10.2, so I just put it in the middle by default
    
    
More Text
    Set the Number of Lines parameter to show or hide lines.


-------------------------------------------
Braille Spec Used
-------------------------------------------

    Measurement                         Min             Max
    Dot Base Diameter                   1.5 mm          1.6 mm
    Dot Spacing (same cell)             2.3 mm          2.5 mm
    Cell Spacing (between cells)        6.1 mm          7.6 mm
    Dot Height                          0.6 mm          0.9 mm
    Line Spacing (cell directly below)  10.0 mm         10.2 mm

    The Indenter's dots come out a little wider at the base than
    this spec because of the 2mm ball, but braille readers have
    tested them and they read well.
    The Embosser's dots match the spec.
    

------------
--NOTES-----
------------

I have not tested the limits yet, but it should be able to handle
at least 2 instances on a surface.

SEO
Blender braille
3D print braille
geometry nodes braille
tactile graphics Blender
accessible 3D printing
braille addon Blender
2mm braille beads
braille indenter generator
braille embosser Blender
