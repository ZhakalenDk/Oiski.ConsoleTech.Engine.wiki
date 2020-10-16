# Tutorials

Welcome to the tutorial section of the Wiki.\
Here you will find example on how to use the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine) and its features.\
**Note:** _I assume that you know how to download and reference a DLL file to Visual Studio or whatever IDE you're using._ 

## Table of Contents
- [Simple Menu System](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#simple-menu-system)
  - [Setup](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#setup)
  - [Step 1 - Setting Up the Engine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#step-1---setting-up-the-engine)
  - [Step 2 - Defining The Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#step-2---defining-the-menu)
  - [Step 3 - Main Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#step-3---main-menu)
  - [Step 4 - Text Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#step-4---text-menu)
  - [Step 5 - Test Application](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#step-5---Test-Application)

## Simple Menu System
### Setup
Before we begin writting the menu system you will have to make sure that you have the correct version of the library.\
Download [OiskiEngine V1.0](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/releases/download/v1.0/OiskiEngine.zip) (_If you want the **source code** for this tutorial you can access it [Here](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/releases/tag/v1.0)_).

Now that we're using the same library there's only one thign left to do before we can begin writing our system.
We need ot make sure we're importing the Library.
The root namespace for the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine) is:
```cs
using Oiski.ConsoleTech.Engine;
```
We're gonna build a simple application that can write text from a [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) to a text file.

### Step 1 - Setting Up the Engine
Let's set up the engine to behave as we want it to.
First of all, I want to restrict any input from the user on the horizontal axis of the screen.
I can to that by defining how the engine should treat that axis.
After we've locked the x-axis we can set the engine to run.
THe following code does exactly that:
```cs
static void Main(string[] args)
{
    OiskiEngine.Input.SetNavigation("Horizontal", false);
    OiskiEngine.Run();
}
```
Now we're ready to build our menues.

### Step 2 - Defining the Menues
The Engine features several types of [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) we can utilize when building our basic menu system
We will use the following [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control):
- [Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Menu)
- [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label)
- [Option](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Option)
- [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField)

We'll begin with defining which menues we want to use.
I'm going to write two menues I can switch between.
The fist menu (_main menu_) will only consist of [Option](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Option) [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) and a [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) as header.
The second menu will consist of two [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control), a [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) as header, and an [Option](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Option) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) for going back to our _main menu_.

First I will initialize my two [Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Menu) [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) as static global readonly variables as so:
```cs
static readonly Menu main = new Menu();
static readonly Menu textMenu = new Menu();
```
### Step 3 - Main Menu
Now we can write the code that creates each menu.
We'll begin with our `Main Menu`.
To make the code more readable I will place all the code to create my `Main Menu` inside a static method called `CreateMainMenu` like this:
```cs
public static void CreateMainMenu()
{

}
```

The first [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) we will initialize is the [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control).
The constructor allows for 3 paremeters
1. **Text**
2. **Positon**
3. **Whether or not the program should attach it to directly to the engine**

I will set the text to be `Oiski's Text Writer`.
The position for the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) on the x-axis should be set to the lenght of the [Labels](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) text subtracted from half the width of the console window.
We do this to center the [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control).
And because I don't want the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) to be attached directly to the engine (_We want it to be attached to our [Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Menu) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)_) I will set the last _optional_ parameter to false.
```cs
Label header = new Label("Oiski's Text Writer", _attachToEngine: false);
header.Position = new Vector2(Console.WindowWidth / 2 - header.Text.Length, 0);
```
The same rule regarding the 3rd parameter goes for all [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) that use a [Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Menu) ``
Control.
Now that we have our [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) let's build our buttons.
We do this by initializing a new instance of the [Option](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Option) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control).
This control is rather special, as it derives from [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) and can therefore be selected with input from the user.
I'll begin with the button we want to use for switching our `Text Writer Menu`.
The [Option](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Option) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) can take 3 paremeters. Like the [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) these parameters are as follows:
1. **Text**
2. **Positon**
3. **Whether or not the program should attach it to directly to the engine**
The text for this [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) will be `Write To File`.
I will then set the horizontal position to 25 (_Magical Number_) and the vertical position to be the vertical position of our `header` [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) plus 6 (_Again Magical Number_).
When using [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) that derive from [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) we need to specify, at which `Selectable Index` we want our [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) to be positioned.
I will therefore set my button to have an index of 0 on both the x- and y-axis.
The last thing we need to do is tell the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) how to behave when it has been selected (_Not Navigated to, when the control is targeted and the enter key is presset_).
I use a simple `Lambda Expression` to set the `Main Menu` to be hidden and the `Text Writer Menu` to be shown, but you can use whatever comes natural to you.
The code would look like this:
```cs
Option nextMenu_button = new Option("Write To Text", new Vector2(25, 6), _attachToEngine: false)
{
    SelectedIndex = new Vector2(0, 0)
};
nextMenu_button.BorderStyle(BorderArea.Horizontal, '~');

nextMenu_button.OnSelect += (s) => { main.Show(false); textMenu.Show(true); };
```

I'll do the same for the `Exit Button`. I will however, set the `SelectedIndex` to `0,1` and the `OnSelected` event will be set to exit the application like so:
```cs
Option exit_button = new Option("Exit", new Vector2(nextMenu_button.Position.x, nextMenu_button.Position.y + 3), _attachToEngine: false)
{
    SelectedIndex = new Vector2(0, 1)
};

exit_button.OnSelect += (s) => Environment.Exit(0);
```

I seperate the initialization code by regions so that they wont clutter up (_Altough this will be more visible in the source code_).
The final code Should look something like this:
```cs
public static void CreateMainMenu()
{
    #region Initialize Controls

    #region Header
    Label header = new Label("Oiski's Text Writer", _attachToEngine: false);
    header.Position = new Vector2(Console.WindowWidth / 2 - header.Text.Length, 0);
    #endregion

    #region Next Menu Button
    Option nextMenu_button = new Option("Write To Text", new Vector2(25, 6), _attachToEngine: false)
    {
         SelectedIndex = new Vector2(0, 0)
    };
    nextMenu_button.BorderStyle(BorderArea.Horizontal, '~');

    nextMenu_button.OnSelect += (s) => { main.Show(false); textMenu.Show(true); };
    #endregion

    #region Exit Application Button
    Option exit_button = new Option("Exit", new Vector2(nextMenu_button.Position.x, nextMenu_button.Position.y + 3), _attachToEngine: false)
    {
        SelectedIndex = new Vector2(0, 1)
    };

    exit_button.OnSelect += (s) => Environment.Exit(0);
    #endregion
    #endregion

    #region Add Controls to the Main Menu
    main.Controls.AddControl(header);
    main.Controls.AddControl(nextMenu_button);
    main.Controls.AddControl(exit_button);
    main.Show(true);
    #endregion
}
```

Now call the `CreateMainMenu` from Main.
```cs
static void Main(string[] args)
{
    OiskiEngine.Input.SetNavigation("Horizontal", false);
    OiskiEngine.Run();
    CreateMainMenu(); 
}
```

If you run the application at this point, you should see something along the lines of this (_Nevermind the text in the background. My Console is transparent_):\
![OiskiEngine_SimpleMenu_Tutorial_1](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/blob/Tutorials/Simple_Menu/Tutorial_Images/OiskiEngine_SimpleMenu_Tutorial_1.JPG)

### Step 4 - Text Menu
In the `Text Menu` we're gonna do much of the same as when we created our `Main Menu`.
We'll begin with creating a new static method called `CreateTextMenu`.
Here we will follow the same procedure at previously where we created a `Header` [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label). (_For simplicity we just duplicate the one we made for the `Main Menu`_):
```cs
Label header = new Label("Oiski's Text Writer", _attachToEngine: false);
header.Position = new Vector2(Console.WindowWidth / 2 - header.Text.Length, 0);
```
The next [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) we're gonna initialize is a [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField), which takes in the following parameters when constructing the instance:
1. **Text**
2. **Position**
3. **Whether or not to attach the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) directly to the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine)**

We already talked about these parameters in the previous step from [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) and [Option](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Option) [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control), so I'm not gonna talk about them again.
The [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) is derived from the [Option](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Option) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control), which makes it inherite from [SelectableControl]().
This means that we must set the `SelectedIndex` property for this [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) as well, which I will set to `0,0` as it's the first [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control), and because I want it to be targeted when the `Text Menu` is shown, I will add the following line as well underneath the constructor call.
```cs
toWriteToFile.BorderStyle(BorderArea.Horizontal, '~');
```
However, before that we must write the construction first.
I will set the text to `Type Somehting in me!` and the position to be 25 (_Magical Number_) on the horizontal axis.
On the vertical axis I will set the position to be the positon of the `Header` [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) plus 6 (_Also a Magical Number_).
As mentioned above I will set the `SelectionIndex` to `0,0`.
The key difference between an [Option](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Option) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) and the [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) is that, of course, the [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) supports user input as text.
However, the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) also contains properties that can define how the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) should behave when selected.
We're gonna use `EraseTextOnSelect`, which is gonna do exactly what it says and erase the text that is written in the [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) upon selection. We're gonna set it to true, as we want the [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) to be empty when we wanna write in it.
We're also gonna use `ResetAfterFirstWrite`, which is gonna reset the the `EraseTextOnSelect` property back to false after the first selection.
The reason we're doing this is because we don't want the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) to erase whatever we ourselves typed in.
The code would look somehting like this:
```cs
TextField toWriteToFile = new TextField("Type Somehting in me!", new Vector2(25, header.Position.y + 6), _attachToEngine: false)
{
    SelectedIndex = new Vector2(0, 0),
    EraseTextOnSelect = true,
    ResetAfterFirstWrite = true             
};
```
Now we're gonna implemented the actual magic that enables us to write to the textfile.
For this I'm going to write a new static method that takes in a [SelectableControl]() as parameter, to match the event property `OnSelect` from the [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField).
I will not go into how the following code works, as I'm only demonstrating how to use the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine) but here's the code, which you can copy/paste into your program.
```cs
/// <summary>
/// Write whatever's inside <paramref name="_control"/>.Text to a file
/// </summary>
/// <param name="_control"></param>
private static void WriteToFile(SelectableControl _control)
{
    string path = Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location);  //  Get the directory the application is executing in
    using ( StreamWriter writer = File.CreateText($"{path}\\SimpleMenu.txt") )
    {
        writer.WriteLine(_control.Text);
    }
}
```
Just know that the [SelectableControl]() that is parsed in as parameter refers to the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) that triggers the event.
We can now set the `OnSelect` property like this:
```cs
toWriteToFile.OnSelect += WriteToFile;
```
The next line to add would be to set the border style that I mentioned earlier.
```cs
toWriteToFile.BorderStyle(BorderArea.Horizontal, '~');
````

Now we're ready to create the `Back Button` so that we can go back to our `Main Menu`.
The [Option](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Option) ´Control´ is almost an exact copy of the `Exit Button` form our `Main Menu`, so I'm not gonna go into detail here, as everything has been explained in [step 3]().
Here's the code, though:
```cs
Option back_button = new Option("Back", new Vector2(toWriteToFile.Position.x, toWriteToFile.Position.y + 3), _attachToEngine: false)
{
    SelectedIndex = new Vector2(0, 1)
};

back_button.OnSelect += (s) => { textMenu.Show(false); main.Show(true); };
```
The last thing we need to do is add the [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) to the `Text Menu` and set the [Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Menu) as hidden.
```cs
textMenu.Controls.AddControl(header);
textMenu.Controls.AddControl(toWriteToFile);
textMenu.Controls.AddControl(back_button);
textMenu.Show(false);
```

The entire method should look like this now:
```cs
private static void CreateTextMenu()
{
    #region Initialize Controls

    #region Header
    Label header = new Label("Oiski's Text Writer", _attachToEngine: false);
    header.Position = new Vector2(Console.WindowWidth / 2 - header.Text.Length, 0);
    #endregion

    #region Write To File Text Field
    TextField toWriteToFile = new TextField("Type Somehting in me!", new Vector2(25, header.Position.y + 6), _attachToEngine: false)
    {
        SelectedIndex = new Vector2(0, 0),
        EraseTextOnSelect = true,
        ResetAfterFirstWrite = true
                
    };
    toWriteToFile.OnSelect += WriteToFile;
    toWriteToFile.BorderStyle(BorderArea.Horizontal, '~');
    #endregion

    #region Back Button
    Option back_button = new Option("Back", new Vector2(toWriteToFile.Position.x, toWriteToFile.Position.y + 3), _attachToEngine: false)
    {
        SelectedIndex = new Vector2(0, 1)
    };

    back_button.OnSelect += (s) => { textMenu.Show(false); main.Show(true); };
    #endregion
    #endregion

    #region Add Controls to the Main Menu
    textMenu.Controls.AddControl(header);
    textMenu.Controls.AddControl(toWriteToFile);
    textMenu.Controls.AddControl(back_button);
    textMenu.Show(false);
    #endregion
}
```

We can now add our `CreateTextField` method to our `Main`, which should look this this now:
```cs
static void Main()
{
    OiskiEngine.Input.SetNavigation("Horizontal", false);
    OiskiEngine.Run();
    CreateMainMenu();
    CreateTextMenu();
}
```
If you run the application now, you should be able to navigate the the `Text Menu`, which should look like this:
![OiskiEngine_SimpleMenu_Tutorial_2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/blob/Tutorials/Simple_Menu/Tutorial_Images/OiskiEngine_SimpleMenu_Tutorial_2.JPG)

### Step 5 - Test Application
You can now test the application.
If it works you should be able to press enter on the [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) and type something into it and press enter again to stop typing.
If everything works as intended you should find a file at `bin\Debug\netcoreapp3.1\SimpleMenu.txt`, which you can find if you navigate to your project folder on your computer.
The file should contain whatever your wrote into the [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField)