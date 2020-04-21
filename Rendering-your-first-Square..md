# Rendering your first Square.

This is the third wiki page in the tutorial if you are stuck please refer back to the previous two pages being in order as
* Setting up a project.
* Getting Started.

Now that you have all caught up lets get onto rendering our first square.

Starting first you should have a program file that looks similar to this piece of code.
```cs
using SubrightEngine;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Demonstration
{
    public class RenderWindow : Canvas
    {
        static void Main(string[] args)
        {
            RenderWindow window = new RenderWindow();
            window.Run(new AppConfiguration("Subright Demonstration"));
        }

        protected override void Draw(AppTime time)
        {
            base.Draw(time);
        }

        protected override void Initialize(AppConfiguration demoConfiguration)
        {
            base.Initialize(demoConfiguration);
        }
    }
}
```

If not please refer to the pages previously referred above.
If so lets Continue!

So to start we will be focusing purely on this part here.
```cs
        protected override void Draw(AppTime time)
        {
            base.Draw(time);
        }
```

As said in past pages, this method is the one that repeats on every frame per second, which in return makes it perfect for using as our drawing method also being that it is named Draw which also means that it is intended for drawing anyway...
Anyway getting on with the tutorial we would need to have a look at what drawing methods are available to use, i should have put up a page on about all of the drawing methods.. if not dont worry it will be coming soon! i promise!

anyway.. again adding on to the tutorial you should see that draw method further up on the page. We need to add some code to it!
The main code to draw a square or well a sample square we are thinking of is a 50x50pixel square with the position of 10x10pixels on the screen. to do this we need to add this line after the `base.Draw(time);` piece of code
Which displayed here

`DrawRect(new Rectangle(new Vector2(10, 10), new Vector2(50, 50)), Color.White, DrawMode.DIRECT);`

inside the brackets of DrawRect();
we want to create a new Rectangle. so we do that by telling the code we want a `new Rectangle` dont forget to put brackets after that otherwise we will get an error. and we do not want errors!

The two vectors mean.

The first "Vector2" or a easier name will be "Position" (`new Vector2(10, 10)`) is telling the code where we want to place the square.

And the second "Vector2" or another easier name will be "Size" (`new Vector2(50, 50)`) is telling the code or computer what size we want the square to be.

In between these two Vectors make sure that you include a comma "," as it will cause an error too!
Once you have finished that Include a comma afterwards which will finish the `new Rectangle("Position", "Size")` we created earlier, as we also need to add a color and a render mode.

As seen in the preview of the code after the comma for the `new Rectangle("Position", "Size")','` we need to add a color!
psst! the easiest way to add color is to use one of the templates used by the pallets in the IntelliSense or Roslyn code completion.

Once you've picked your colour afterwards we need to create a comma again after the for example `Color.White` to avoid errors as we need to add a render mode!

Now there is too render modes at this point in update!
`DrawMode.DIRECT` - This one draws the pixel directly on the canvas without any hassle.
`DrawMode.ARRAY` - This one creates a pixel object to easily organize out of a list in `Canvas.ScreenRender` it is a bit finicky but there is ways of getting this working, properly but for beginner users its recommended to use the Direct mode.
