Example,

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using FruityUI;

namespace YourPluginNamespace
{

    // class name can be called whatever
    class Settings : ISettings
    {

        // Required
        public string _database;
        public string database { get { return _database; } }

        public Settings(string db)
        {
            _database = db;
        }

        // Settings that are saved, and updated must contain a getter/setter

        public string example { get; set; }

    }

    // class name can be called whatever
    class Plugin : IPlugin, IDisposable
    {

        public string author { get { return "YourName"; } }
        public string name { get { return "Plugin Name"; } }
        public string description { get { return "Description"; } }

        private Settings settings;

        protected static Core core;

        public Plugin(Core c)
        {
            core = c;
            settings = new Settings(_name);
            core.getSettings(settings); // update settings
            core.updateSettings(settings); // save settings
        }

        ~Plugin()
        {
            Dispose();
        }

        public void Dispose()
        {
            core.updateSettings(settings); // if you are using settings, save on Dispose to not have a risk of loosing data.
            GC.SuppressFinalize(this);
        }

    }

}
```