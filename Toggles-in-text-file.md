Create a text file with your toggles

    # some flags
    MySuperFeature = true
    NotYetReleasedFeature = false

Startup code

    //Keep a reference to this instance
    IToggleChecker toggleChecker = new ToggleChecker(new FileProvider(new FileReader(pathToMyFile)));
    //later in your  
    if(toggleChecker.IsEnabled("MySuperFeature"))
       doMyStuff();

