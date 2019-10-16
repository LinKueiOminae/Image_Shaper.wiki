Welcome to the Image_Shaper wiki!
Just some notes, what to take care of when developing Image Shaper.

1. I would like to keep it as a .NET Framework 3.5 project as long as possible, to provide downwards compatibility

2. It shouldn't turn into a full editor, like drawing on frames and other pixel manipulation. For that SHP Builder and external image editors can be used.

A few features that might be interesting:
-Offset for frames, allowing to nudge a frame left/right or up/down
-A new/better color matching algorithm.
-An option to raise the visible columns from 3 to a higher number, for the rare case someone has to combine 4 or more different render passes into a single frame