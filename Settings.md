Each plugin has an ability to store data into FruityUI database. This is how it works,
```c#
using FruityUI;

class Settings : ISettings {
     
    // Required
    public string _database;
    public string database { get { return _database; } }

    public Settings(string db){
        _database = db;
    }

    // Your settings 
    public string someString { get; set; }

}
```

Within your plugin, create this class, and pass your plugin name to settings constructor.

You load data using ```core.getSettings(<T>ISettings)```, and save using ```core.updateSettings(<T>ISettings)```