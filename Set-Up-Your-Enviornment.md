## Download Needed Software 
- [Warcraft 3 Reforged](https://us.shop.battle.net/en-us/family/warcraft-iii) or the original Warcraft 3 - I'm not sure if you can even buy the original wc3 anymore, but you might already have it from back in the day. 
- [Visual Studio 2019](https://visualstudio.microsoft.com/vs/) - IDE used to write/build code 
- [Git](https://git-scm.com/downloads) - Used to get the libraries you'll need off the internet. Though not strictly necessary, writing code without version control is a horrible idea in my opinion and I'm only gonna explain how to do things with git. 

I'm not gonna go into detail regarding using visual studio, I'm just gonna assume the reader has a basic knowledge of it. 


## Clone the Template 
While you could start a project completely from scratch and add dependencies to the necessary projects, that's kind of a waste of time. Drake53 has provided a minimal template that's a great starting point. It's hosted on GitHub at [https://github.com/Drake53/War3Map.Template](https://github.com/Drake53/War3Map.Template). 

First open up a command prompt. 

Then navigate to where you want to put this project with the cd command, which might look something like

`cd C:\Users\Qbz\Desktop\War3CSharpTutorial\1-SetUpEnviornment`

Next, clone the template. 

`git clone https://github.com/Drake53/War3Map.Template.git `






## Set Values in War3Map.Template.Launcher

Open up War3Map.Template.sln with Visual Studio 2019. In the solution explorer tab, you should see two projects: War3Map.Template.Launcher and War3Map.Template.Source. Launcher is responsible for building the map and then making Warcraft 3 open it. Source is where you put the code for you map. We're gonna start by looking at launcher. Make sure Launcher is the start up project. You should be able to build/run launcher out of the box without any changes. When it runs in this initial state, it will just open up an explorer window in the artifacts subfolder, which is where the map that just got built is placed. 


We want this to open Warcraft 3 and load straight into our map. 
Take a look at Launcher's Program.cs file. 

