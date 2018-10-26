# Overview
Commands encapsulate almost every possible action a user can execute on the drawing app.  All commands are objects which can be represented by an array of some sort, which is used to transmit the command to the server and other clients in real-time. Every command has a unique identifier, which can be used to relate one command to another.  There are three types of commands, as follows:

## Shape
A shape is used for anything that can be represented by four points (a rectangle).  This can be basic shapes like triangles, squares, and circles, or more complicated shapes like a resistor or a star.  A default hitbox is provided for all shapes, based on the rectangle that defines it.  This can and should be overwritten, as it will likely be a poor fit for most shapes.  All shapes can be abstracted into the following array: `[start_x, start_y, width, height, stroke_color, fill_color, fill_enabled, line_width, rotation_angle, id]`
## Path
A path is used for anything that cannot be represented by four points, such as freehand drawing.  Thus, this datatype is used for freeform lines and the eraser tool, and is stored as a collection of points.  Objects of this type are currently non-selectable, and thus do not need a hitbox (this may change in the future).  All paths can be abstracted into the following array: `[start_x, start_y, stroke_color, line_width, coords, id]`

## Command
Whereas the commands of the Shape and Path type create a new object on the canvas, the Command type is used to edit existing objects.  Examples of current commands include moving and rotating shapes.  There is no set format for the array of a command.  Thus, it must be set individually in a `YourCommand.package()` method.  Thus, the Command type can be used as a catch-all for anything that does not fit into the Shape or Path definition.  

It should be noted that all Shapes and Paths are technically abstracted into an AddShape command, although this need not be of concern.

## Other Possibilities
A 'ShapePlus' command is planned, which would allow the definition of a Shape, but with some extra piece of information.  For example, a textbox is a shape- a rectangle- but with an extra piece of data-- the text.  The same could be said for an image.

# Creating a New Command
todo