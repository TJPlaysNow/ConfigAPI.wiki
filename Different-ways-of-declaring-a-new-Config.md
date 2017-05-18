There are several ways of creating a Config. You will learn how to use each way here!

Here are the several ways:

    Config(String path, String fileName, ConfigCreate configCreate, Plugin plugin)
    Config(String path, String fileName, Plugin plugin)
    Config(String path, String fileName, String deffault, ConfigCreate configCreate, Plugin plugin)
    Config(String path, String fileName, String deffault, Plugin plugin)

Now that we have that down let's talk about ehm.

    Config(String path, String fileName, ConfigCreate configCreate, Plugin plugin)
This is the best one to use. Path, FileName, and Plugin are explained in [Creating a Config](https://github.com/TJPlaysNow/ConfigAPI/wiki/Creating-a-config) ConfigCreate is a class that has one overidable method. This method must be used in order to have code run on config creation. When declaring a config with this it should look like this:

    config = new Config("plugins/config", "config.yml", new ConfigCreate() {
    	@Override
    	public void configCreate() {
    		/** Stuff happens here */
    	}
    }, this);

The last important thing to talk about is this one:

    Config(String path, String fileName, String default, ConfigCreate configCreate, Plugin plugin)
The default refers to a default file in the .jar when you export similar to the plugin.yml, a new file should be created maybe config.yml and stored in the same place as plugin.yml and any other .yml file. To use this just add a string with the name.yml and or path/name.yml.