To use Core's API you first got to add Core.jar to your external jar files. The following code is required to use the API in your plugin:

	    @Listener
	    public void onServerStarting(GameStartingServerEvent event) {
	    	
	    	CoreAPI api;
	    	
	    	Optional<CoreAPI> optional = game.getServiceManager().provide(CoreAPI.class);
	    	if(!optional.isPresent()) api = optional.get();
	    	
	    }

Don't forget to make sure your plugin loads after Core by adding the following option: **dependencies = "required-after:Core"**

	@Plugin(id = "Example", name = "Example Plugin", dependencies = "required-after:Core")


***


##CoreAPI Functions:

**public boolean addBan(String uuid, String sender, String reason, double time, double duration)**

uuid = The target's uuid

sender = Sender issuing the ban

reason = The ban's reason

time = Time the ban has been issued. Usually you go with System.currentTimeMillis()

duration = If the ban is permanent you go with 0. Otherwise you do: (System.currentTimeMillis() + TIME_IN_MILLISECONDS)

**Example:** ("my-unique-id, "creepsterlgc", "griefing my house", System.currentTimeMillis(), System.currentTimeMillis() + 1000 * 3600)
Would ban "my-unique-id" for 1 hours