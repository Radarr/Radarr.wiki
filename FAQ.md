### Why can't I add a new movie to Radarr?

Radarr uses themoviedb.org for movie information and images like fanart, banners and backgrounds. Generally, there are a few reasons why you may not be able to add a movie:

* TMDb doesn't like special characters to be used when searching for movies through the API (which Radarr uses), so try searching a translated name, and/or without special characters.
* The movie hasn't been added to TMDb yet, follow their [guide](https://www.themoviedb.org/documentation/editing/movies) to get it added.

### Can all my movie files be stored in one folder?

At this time, it isn't supported. The root of the reason is that Radarr is a fork of Sonarr, where every show has a folder. This limitation is known to be a pain point for many users and there is a [feature request](http://feathub.com/Radarr/Radarr/+29) to add support and the developers have it on their roadmap of things to implement.

### Can I update Radarr inside my Docker container?
Docker containers are meant to be static, they should never update themselves in any way. It is a primary philosophy of Docker. Database issues can be caused for Radarr if you upgrade your installation inside to the most recent nightly, then update the docker container itself which might downgrade to an older version.

[Linux|Server.io's radarr docker image](https://hub.docker.com/r/linuxserver/radarr/) tracks releases while [hotio's radarr docker image](https://hub.docker.com/r/hotio/radarr/) tracks nightly.