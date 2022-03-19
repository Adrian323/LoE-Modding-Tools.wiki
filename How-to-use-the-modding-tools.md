We're using [Trivial Interactive's Umod 2.0](https://trivialinteractive.co.uk/products/documentation/umod_20/UserGuide.pdf). 

## Creating a new mod

You can open the export menu from Mod Tools => Export Settings

![image](https://user-images.githubusercontent.com/9334047/158476365-530e6299-6c93-4bfb-8e2a-87c53df2df86.png)

In order to export mods, you'll have to create a new mod profile

![image](https://user-images.githubusercontent.com/9334047/158476293-763b9b32-4148-47f0-9ce8-43d0a6269cf2.png)

You'll have to fill in the mod directories

![image](https://user-images.githubusercontent.com/9334047/158478136-88b1b5fe-8d79-4e37-99a1-8968e68ae6fa.png)

<b>Mod Asset Directory:</b> this is the mod directory. Everything from inside this directory will be exported to the mod package.

<b>Mod Export Directory:</b> the directory where the mod will compile. You can export the mod directly to Legends of Ellaria's folder

## Mod structure

Anything you place inside the <b>Mod asset directory<b/> is exported to the mod file.

- Anything you place inside the folder <b>Autoload</b> will be loaded automatically
- Anything that isn't inside the <b>Autoload</b> will <b>NOT</b> be loaded automatically.
- You need to place a prefab in the <b>AutoLoad</b> with a script derived from <b>ModLogics_Base</b>. This script will act as the mod manager.

## the ModLogics_Base script

Legends of Ellaria connects to your mod by running a class derived from the <b>ModLogics_Base</b>. This class has virtual methods that you can use at specific stages of the game. You need to place this class into an <b>AutoLoad</b> folder.

### For more information, [visit the ModLogics_Base main article.](https://github.com/Adrian323/LoE-Modding-Tools/wiki/The-ModLogics_Base-script)