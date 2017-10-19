#The format
MDX is a binary model format. 
It is a recursive structure that consists of chunks and objects. 
A chunk is a block of data (bytes), that always starts with a 4 byte tag that represents it. 
A chunk's length may be varying.
I will use the following terminology to speak of the format:
* TBC abbreviation stands for "to be confirmed". 
* A chunk's total size is it's size from the start to the end, including the tag.
* A chunk is called optional, if it might not be present at a stated location.
* A chunk is called primary, if it's a part of the root MDLX chunk.
* A chunk is called fixed, if it's length does not depend on it's contents and is always the same.
* A chunk is called sized, if the 4 bytes after the tag encode a uint that represents this chunk's internal size in bytes.
* A chunk's internal size is it's total size minus the 4 tag bytes and minus 4 size bytes, if the chunk is sized.
* A chunk is called an array, if it's first 4 bytes represent the uint amount of objects of the same type, and afterwards there are exactly that amount of objects of the aforementioned type. In this case the amount of objects will be called the objective size.

#MDLX -- The model
The root chunk of the file is the MDLX chunk. 
It is not sized, not fixed and not optional. It's total size always equals the size of the whole file.
The MDLX chunk might consist of the following chunks in arbitrary order, all of which are primary, optional and sized
* VERS -- Version (fixed)
* MODL -- Model info (probably fixed, TBC)
* SEQS -- Sequences
* GLBS -- Global sequences
* TEXS -- Textures
* SNDS -- Soundtracks
* MTLS -- Materials
* GEOS -- Geosets 
* GEOA -- Geoset animations
* BONE -- Bones
* LITE -- Lights
* HELP -- Helpers
* ATCH -- Attachments
* PIVT -- Pivots
* PREM -- Particle emitters
* PRE2 -- Particle emitters2
* RIBB -- Ribbon emitters
* EVTS -- Events
* CAMS -- Cameras
* CLID -- Colliders

The exact structure of the chunks and objects can be seen in the Editor.ModelRepresentation.Chunks/Objects namespaces, or [here](http://gamedevs.org/uploads/mdx-warcraft3-file-format.txt). From here on I will only consider the specifics of certain chunks and objects, not their binary representation.

