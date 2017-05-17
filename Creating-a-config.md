# To create and use configs to your advantage follow this quick tutorial!

First, you should add the Config API to your Build Path just like you did for Spigot.

Now you're going to start off by adding a new variable in your code.

    public Config config;


After that you will want to add a declaration in your onEnable like so.

    @Override
    public void onEnable() {
    	config = new Config("plugins/[yourPluginName]", "config.yml", this);
    }
The first string is the path to the config file. It is preferred that you use plugins/[yourPluginName] however you don't have to. The next String is the name of your config file, this can be anything. You must keep the .yml at the end though. The last part, 'this' refers to the class being of instance plugin.


Now to use the config to save and read data all you have to do is:

    config.getConfig().set("this.is.a.location", ThisIsAVariable);
and

    config.getConfig().get<type>("this.is.a.location");
The first code block sets a variable inside the config to save for later. The next code block will get a <type> of variable you can define the type being almost anything. "this.is.a.location" is a location within the config under a hierarchy tree. If you set a to equal a different variable everything in the next step of location will be removed!

After you edit your config you must save it!

    config.saveConfig();


That is the basics to know in order to use the Config API effectively. There are some additional things found on other pages.