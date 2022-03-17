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

Anything you place inside the <b>Mod asset directory</> is exported to the mod file.

- Anything you place inside the folder <b>/Autoload</b> will be loaded automatically
- Anything that isn't inside the <b>/Autoload</b> will <b>not</b> be loaded automatically.
