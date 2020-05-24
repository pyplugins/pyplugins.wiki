Minimum requirements:

- The main class has to be extended from PythonPlugin class. (You don't have to
import it, because it is auto imported on startup of loader plugin).
- Your main class must have onEnable() and onDisable() methods.

File: `/plugin.yml`
*********
``` yaml
name: SamplePlugin
main: SampleClass
version: 0.1-dev
commands:
    samplecommand:
        description: send a sample message
        usage: /<command>
```

File: `/plugin.py`
*********
``` python
class SampleClass(PythonPlugin):
    def onEnable(self):
        print "sample plugin enabled"

    def onDisable(self):
        print "sample plugin disabled"
```

Next steps to make your own plugin you can find on [official Spigot plugin development page](https://www.spigotmc.org/wiki/spigot-plugin-development/) or [official Spigot javadoc](https://hub.spigotmc.org/javadocs/).