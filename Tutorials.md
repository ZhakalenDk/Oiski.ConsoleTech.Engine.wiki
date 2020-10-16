# Tutorials

Welcome to the tutorial section of the Wiki.\
Here you will find example on how to use the `OiskiEngine` and its features.\
**Note:** _I assume that you know how to download and reference a DLL file to Visual Studio or whatever IDE you're using._ 

## Table of Contents
- [Simple Menu System](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#simple-menu-system)
  - [Setup](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#setup)
  - [Step 1 - Defining The Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Tutorials#step-1---defining-the-menu)

## Simple Menu System
### Setup
Before we begin writting the menu system you will have to make sure that you have the correct version of the library.\
Download [OiskiEngine V1.0](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/releases/download/v1.0/OiskiEngine.zip) (_If you want the **source code** for this tutorial you can access it [Here](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/releases/tag/v1.0)_).

Now that we're using the same library there's only one thign left to do before we can begin writing our system.
We need ot make sure we're importing the Library.
The root namespace for the `OiskiEngine` is:
```cs
using Oiski.ConsoleTech.Engine;
```
We're gonna build a simple application that can write text from a [TextField]() to a text file.

### Step 1 - Defining the Menu

The Engine features several types of `Controls` we can utilize when building our basic menu system
We will use the following `Controls`:
- [Menu]()
- [Label]()
- [Option]()
- [TextField]()

We'll begin with defining which menues we want to use.
I'm going to write two menues I can switch between.

The fist menu (_main menu_) will only consist of [Option]() `Controls` and a [Label]() as header.
The second menu will consist of two [TextField]() `Controls`, a [Label]() as header and an [Option]() `Control` for going back to our _main menu_