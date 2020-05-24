
----

### Error `[org.bukkit.craftbukkit.v1_15_R1.CraftServer] org/python/core/PyObject initializing PyPlugins v0.0.1 (Is it up to date?) java.lang.NoClassDefFoundError: org/python/core/PyObject` when used PyPlugins without Jython


**A:** Should add [Jython 2.7.2 (standalone recomended)](https://mvnrepository.com/artifact/org.python/jython-standalone) to `server/lib/` directory with name `jython.jar` or try to use `PyPlugins-with-jython-*.*.*.jar`

----