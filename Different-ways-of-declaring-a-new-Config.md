## There are several ways of creating a Config.
You will learn how to use each way here!

Here are the several ways:
```
Config(String path, String fileName, Plugin plugin)
Config(String path, String fileName, Runnable configCreated, Plugin plugin)
```
Now that we have that down let's talk about ehm.

```
Config(String path, String fileName, Runnable configCreate, Plugin plugin)
```
This is the best one to use. Path, FileName, and Plugin are explained in [Creating a Config](https://github.com/TJPlaysNow/ConfigAPI/wiki/Creating-a-config) ConfigCreate is a runnable class. When declaring a config with this it should look like this:
```
config = new Config("plugins/config", "config.yml", () -> {
	/** Stuff happens here! */
}, this);
```


## You may remember other ways..
Well with the newest update those have been disabled and changed.