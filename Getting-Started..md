# Getting Started.

Click on the project again just like how you did with adding references to the project but this time we are going to go down to "Class...", instead. As shown in the picture below.

![](https://imgur.com/tyVeccq.png)

Once clicked on it should bring you to a window very similar to the image below if not exact.

![](https://imgur.com/90RV1Rk.png)

Customize the name down below and then click "Add", this will be your main project file.
Once your in it should give you a template of or similar to the one shown below. On Visual Studio it should be close to the top left corner for people who use the default layout like this.

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Demonstration
{
    public class RenderWindow
    {
    }
}
```

To connect your project with the Subright Engine you will need to add `using SubrightEngine;` into your what i call the "references list", which will allow your project to give you recommendations on about the code your writing and to make your project work properly.

```cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using SubrightEngine;

namespace Demonstration
{
    public class RenderWindow
    {
    }
}
```

Soon after you want to make RenderWindow or whatever your "Project File" is called link up with the main file with the Engine add a `: Canvas` directly after the RenderWindow.

`public class RenderWindow : Canvas`

The main methods to add into this file is Draw, Initialize and a static main method most of all to create a starting point for your new program.
On this point onward its highly recommended to have some sort of programming knowledge, as this part might confuse a few people.
Add these pieces of code to the inside of the "curly brackets", just like this.

```cs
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
```

I will explain each part of the code too you.

```cs
        static void Main(string[] args)
        {
            RenderWindow window = new RenderWindow();
            window.Run(new AppConfiguration("Subright Demonstration"));
        }
```

This block of code is an entry point into your application it serves a purpose of being the event that is fired when your application is fired.

` RenderWindow window = new RenderWindow(); `

This part of the code creates a new instance of itself which is very helpful for starting the Game Engine's code as it helps the "Canvas" class you linked earlier.

` window.Run(new AppConfiguration("Subright Demonstration"));`

This part tells the application it needs to create a new Subright Window as before it is starting the application but as an instance and so a window to display content needs to show for which is what this piece serves.

`new AppConfiguration("Subright Demonstration")` creates a new Configuration for the run code to use to help your application hold information about itself so for in this instance "Subright Demonstration", is the name of the window that is going to be created.

```cs
        protected override void Draw(AppTime time)
        {
            base.Draw(time);
        }

        protected override void Initialize(AppConfiguration demoConfiguration)
        {
            base.Initialize(demoConfiguration);
        }
```

This piece of code gets the event from the linked class for which in this case is "Canvas" and extends them out to here for your use.
Enter your code inside the Draw Method after `base.Draw(time);` and it will repeat the code every frame per second. if you are eager to start now try entering Draw into after and it should bring up methods you can use to draw all sorts of shapes on the screen, or window.
The Initialize Method serves as a purpose of loading content or creating keybinds which will later be in another wiki page.





