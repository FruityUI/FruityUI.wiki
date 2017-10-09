Creating plugins should be easy if you're familiar with C#, and WPF components. FruityUI is built off of WPF because of the benefits of creating components you couldn't with a regular form.

## Lets start developing your first plugin
```c#

class YourPlugin : IPlugin {

    public string author { get { return "YourName"; } }
    public string name { get { return "Plugin Name"; } }
    public string description { get { return "Description"; } }

    // Core functionalities provided by FruityUI
    protected static Core core;

    public YourPlugin(Core _core){
        core = _core;
    }

}
```