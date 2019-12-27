Check out the [1-SetUpYourEnviornment Branch](https://github.com/Qbz23/War3CSharpTutorial/commits/1-SetUpYourEnviornment) to see my commits associated with this section of the tutorial. 

## Download Needed Software 
- [Warcraft 3 Reforged](https://us.shop.battle.net/en-us/family/warcraft-iii) or the original Warcraft 3 - I'm not sure if you can even buy the original wc3 anymore, but you might already have it from back in the day. 
- [Visual Studio 2019](https://visualstudio.microsoft.com/vs/) - IDE used to write/build code. I used Version 16.4.2, but just grabbing the newest version from the link should be fine. 
- [Git](https://git-scm.com/downloads) - Used to get the libraries you'll need off the internet. Though not strictly necessary, writing code without version control is a horrible idea in my opinion and I'm only gonna explain how to do things with git. 

I'm not gonna go into detail regarding using visual studio, I'm just gonna assume the reader has a basic knowledge of it. 


## Clone the Template 
While you could start a project completely from scratch and add dependencies to the necessary projects, that's kind of a waste of time. Drake53 has provided a minimal template that's a great starting point. It's hosted on GitHub at [https://github.com/Drake53/War3Map.Template](https://github.com/Drake53/War3Map.Template). 

First open up a command prompt. 

Then navigate to where you want to put this project with the cd command, which might look something like

`cd C:\Users\Qbz\Desktop\War3CSharpTutorial\1-SetUpEnviornment`

Next, clone the template. 

`git clone https://github.com/Drake53/War3Map.Template.git `

[Relevant Commit ](https://github.com/Qbz23/War3CSharpTutorial/commit/584578c00f5c75d192cf360b30145a33f2bdc153)




## Set Values in War3Map.Template.Launcher

Open up War3Map.Template.sln with Visual Studio 2019. In the solution explorer tab, you should see two projects: War3Map.Template.Launcher and War3Map.Template.Source. Launcher is responsible for building the map and then making Warcraft 3 open it. Source is where you put the code for you map. We're gonna start by looking at launcher. Make sure Launcher is the start up project. You should be able to build/run launcher out of the box without any changes. When it runs in this initial state, it will just open up an explorer window in the artifacts subfolder, which is where the map that just got built is placed. 


We want this to open Warcraft 3 and load straight into our map. Take a look at Launcher's Program.cs file, there are two values you need to change. 

First, you need to tell the Launcher where to find your Warcraft3 executable.This requires setting the Warcraft3ExecutableFilePath variable, which is initially set to null. This might look something like  

```c# 
private const string Warcraft3ExecutableFilePath = "C:\\Program Files (x86)\\Warcraft III Beta\\x86_64\\Warcraft III.exe"; 
```

If you're using reforged, you also need to change Warcraft3CommandLineArgs. The -graphicsapi option needs to be removed and -launch needs to be added 

```c# 
private const string Warcraft3CommandLineArgs = @"-nowfpause -launch "; 
```

This would also be a good time to change OutputMapName if you want to, but it's not necessary. 

```c#
private const string OutputMapName = @"War3CSharpTutorial.w3x"; 
```
 
If everything's working as expected, when you build and run War3Map.Template.Launcher, it should take you into warcraft 3 and load your map. At this point, you'll just see a black screen and the text "Hello World!"

[Relevant Commit ](https://github.com/Qbz23/War3CSharpTutorial/commit/13ca9300cf85c148d7fc359e2a20063a1d928646)

## Edit MapInfo.cs 

You might notice your map is using the default name of "Just another Warcraft III map." You can change this by changing the values in MapInfo.cs You can change values like the Map Name, Description, and Author here. 

[Relevant Commit](https://github.com/Qbz23/War3CSharpTutorial/commit/7e557b0daf0c94a550e636e8ec06a8dbe62b9d59)

## Add Some Custom Code 

Just to make sure everything's set up properly, let's try changing the message that's output when the map starts. Take a look at the other project, War3Map.Template.Source, and open up its Program.cs file. You could just change the string parameter in the DisplayTextToPlayer function, but I'd recommend writing a helper function here. This almost definitely won't be the last time you need to debug print, and I personally found typing out

```c#
DisplayTextToPlayer(GetLocalPlayer(), 0, 0, "TextGoesHere")
```

every time was pretty annoying. So I added a helper function, DebugPrint

```c# 
internal class Helpers
{ 
    public static void DebugPrint(string s)
    {
        DisplayTextToPlayer(GetLocalPlayer(), 0, 0, s);
    }
}
```

Then you can replace the DisplayTextToPlayer call in in the main function and it'll look something like 

```c#
private static void Main()
{
    Helpers.DebugPrint("Hello War3 C#!");
}
```
[Relevant Commit](https://github.com/Qbz23/War3CSharpTutorial/commit/c7a65bc839e83b228248fcadef5339f16daca3ab)
