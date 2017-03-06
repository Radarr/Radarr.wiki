### Weird UI Issues ###
* If you experience any weird UI issues like Movies page not listing or a certain view/sort not working, try viewing in Incognito mode. If that fixes it, clear your browser cache and cookies for your specific ip/domain.

### Mapped Network Drives vs UNC Paths ###
* Using mapped network drives generally doesn't work very well, especially when Radarr is configured to run as a service. The better way to set shares up is using UNC paths. So instead of `X:\Movies` use `\\Server\Movies\`.