Create a text file with your toggles  
(see more examples [here](https://github.com/Teleopti/Toggle.Net/wiki/Built-in-toggle-states))

    # examples of simple true/false toggles
    MySuperFeature = true
    NotYetReleasedFeature = false

Startup code

    IFeatureProviderFactory featureProviderFactory = new FileParser(
         new FileReader(_pathToToggle), new DefaultSpecificationMapper())
    //Keep a reference to this instance
    IToggleChecker toggleChecker = 
         new ToggleConfiguration(featureProviderFactory).Create();
    
    //later in your code
    if(toggleChecker.IsEnabled("MySuperFeature"))
       doMyStuff();
