To use Core's API you first got to add Core.jar to your external jar files. The following code is required to use the API in your plugin:

`	    @Listener`
	    `public void onServerStarting(GameStartingServerEvent event) {`
	    	
                `CoreAPI api;`

	    	`Optional<CoreAPI> api = game.getServiceManager().provide(CoreAPI.class);`
	    	`if(api.isPresent()) API.api = api.get();`
	    	
            `}`