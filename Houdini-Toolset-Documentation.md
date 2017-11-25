This page will cover all the information regarding the Houdini toolset - which includes shelf tools, HDAs, and menu scripts.

## Shelf Tools
Shelf tools are located in the "SDMTools" shelf. Installation does not automatically make the shelf appear. You can add the shelf to your current desktop by clicking the '+' to the right of all the other shelves and going to Shelves > SDMTools.

### Convert to RAT
Converts all referenced image files to RAT format, with the option to scale down and/or limit to a specific resolution.

The default settings for this tool do not perform any scaling on the found images. First, **Global Scale** is calculated on all the images. Any images that still exceed the resolution set in **Max Resolution** will be further scaled down. By default, _None_ means there is no max resolution. Choose _Custom_ if you would like to specify a resolution other than the options provided.

After hitting OK, all image files in the scene will be converted and scaled down according to the input settings. At the end of this conversion process, the parameters that referenced the old image will now point to the .rat version of the file.

## HDAs
### SDM Upload
SCAD specific tool - allows for students to package their HIP file and upload it to a remote farm server while maintaining all relative paths to $HIP.

## Menu Scripts
### Save As Increment
### SDMTools Submenu