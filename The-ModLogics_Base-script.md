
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

