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
- Anything that isn't inside the <b>/Autoload</b> will <b>NOT</b> be loaded automatically.
- You need to place a prefab in the <b>AutoLoad</b> with a script derived from <b>ModLogics_Base</b>. This script will act as the mod manager.

## the ModLogics_Base script

Legends of Ellaria connects to your mod by running a class derived from the <b>ModLogics_Base</b>. This class has virtual methods that you can use at specific stages of the game. You need to place this class into an <b>AutoLoad</b> folder.

### public virtual bool Init()
Is run once when the mod is loaded. Return true if the initialization was successful. If you return false, the mod will not be loaded. By default, the base class returns true

### public string LoadConfig()
Loads the mod config file. Config files exists in <b>[Legends of Ellaria's folder]\ModsConfig\[Your Mod Name].cfg</b>. Returns an empty string if the file was not found.

<b>Example:</b>

``` csharp

    public override bool Init()
    {
        string configData = LoadConfig();

        if (string.IsNullOrEmpty(configData) == false)
        {
            Config = JsonUtility.FromJson<MyModConfig>(configData);
        }

        return true;
    }
```

### public void SaveConfig(string saveData)
Saves the mod config file. Config files exists in <b>[Legends of Ellaria's folder]\ModsConfig\[Your Mod Name].cfg</b>. Will completely override the file

<b>Example:</b>

``` csharp
SaveConfig(JsonUtility.ToJson(Config));
```

### public virtual void OnLoadOrNewGame(string savedData)
Is run at the end of loading a new game or starting a new game. If the mod save file doesn't exists, <b>savedData</b> will be empty
Mods are saved at <b>%APPDATA%\..\LocalLow\Larkon Studio\Legends of Ellaria\Saves_V_0_7_0</b> folder

<b>Example:</b>

``` csharp
    public override void OnLoadOrNewGame(string savedData)
    {
        MyIngameData = JsonUtility.FromJson<InGameData>(savedData);
    }
```

### public virtual string OnSaveGame()
Is run during the saving of the game. You can return null or an empty string to skip saving.

``` csharp
    public override string OnSaveGame()
    {
        return JsonUtility.ToJson(MyIngameData);
    }
```

### public virtual void OnIngameDayPassed()
Is run every in-game day, at exactly 18:00. This method is run right after the daily economic calculation, and is useful for implementing economical or quest related events.

### public virtual void OnIngameHourPassed()
Is run every in-game hour.




