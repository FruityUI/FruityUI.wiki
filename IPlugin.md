Creating plugins should be easy if you're familiar with C#, and WPF components. FruityUI is built off of WPF because of the benefits of creating components you couldn't with a regular form.

## Lets start developing your first plugin
```c#

class YourPlugin : IPlugin {

    private string _name = "Plugin Name";
    private string _description = "";

    public string name { get { return _name; } }
    public string description { get { return _description; } }

    // Core functionalities provided by FruityUI
    protected static Core core;

    public YourPlugin(Core _core){
        core = _core;
    }

}
```