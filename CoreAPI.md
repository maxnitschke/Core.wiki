To use Core's API you first got to add Core.jar to your external jar files. The following code is required to use the API in your plugin:

	    @Listener
	    public void onServerStarting(GameStartingServerEvent event) {
	    	
	    	CoreAPI api;
	    	
	    	Optional<CoreAPI> optional = game.getServiceManager().provide(CoreAPI.class);
	    	if(!optional.isPresent()) api = optional.get();
	    	
	    }

Don't forget to make sure your plugin loads after Core by adding the following option: **dependencies = "required-after:Core"**

	@Plugin(id = "Example", name = "Example Plugin", dependencies = "required-after:Core")