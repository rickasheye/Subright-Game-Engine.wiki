```cs
DrawPixel(x, y, color, name, drawMode);

DrawPixel(x, y, color, drawMode);

```

These are multiple ways you can use to draw a pixel, the name variable is used to create objects for ARRAY mode, they're useless on DIRECT mode, so its recommended for the second method if going direct or the first if going ARRAY.
They both work on either mode. or well at least should. ARRAY mode is a bit buggy at the moment. for which i need to fix it.

Variable reference
x = int mainly used for position etc along the x axis.
y = int mainly used for position etc along the y axis.
color = Color used for depicting the color of the object.
name = string used for giving the object a name in ARRAY Mode.
drawMode = used to depict what drawMode the pixel should be using.

```cs
DrawLine(color, x1, y1, x2, y2, name, drawMode);

DrawLine(color, p1, p2, drawMode)

DrawLine(color, p1, p2, name, drawMode);

DrawLine(color, x1, y1, x2, y2, drawMode);

DrawLine(color, x1, y1, x2, y2, name, drawMode);
```

All these methods listed are used for drawing lines.

Variable Reference.
x1 and y1 = int used for defining the first coordinate to place the starting point to the line.
x2 and y2 = int used for defining the second coordinate to place the ending point to the line.
p1 and p2 = Vector2 used for defining the end and beginning of the line.
color = Color used for depicting the color of the object.
name = string used for giving the object a name in ARRAY Mode.
drawMode = used to depict what drawMode the pixel should be using.

Still in construction.