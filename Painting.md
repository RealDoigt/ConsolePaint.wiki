# Painting
Painting is a static class which offers several basic drawing functions as well as a few advanced ones. 
This class is not very useful to a programmer looking for mostly prebaked stuff, however most of the functions in the library depend on this class; it is the foundation upon which the rest of the library stands.

## Brush
The brush is a public char field which can be modified freely. That char is what will be printed on the screen when you call the basic drawing methods and the ones which use them. It's initial value is the block character '█'.

Here is an example of accessing the brush in C#
```cs
using ConsolePaint;

public static void Main()
{
    // Notice how the field name is not capitalized. Painting.Brush will not work!
    Painting.brush = 'a';
}
```
## Basic drawing methods

### Draw()
Draw is a private method which has two unsigned 16bit integers (short) parameters; posX and posY.
Draw prints the brush character at the screen position of posX and posY.
This method can only be used from within the Painting class as it does no window bound checks nor negative value checks, so use it carefully.
If you plan contributing to ConsolePaint and if you have to use the Draw method, you will be expected to write code which handles these aforementioned checks.

Example code:
```boo
def myDef(x as short, y as short):
    if x < Console.WindowWidth and x > -1 and y < Console.WindowHeight and y > -1:
        Draw(x, y)
```
### DrawCell()

