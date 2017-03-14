### Why can't I add a new movie to Radarr?

Radarr uses themoviedb.org for movie information and images like fanart, banners and backgrounds. Generally, there are a few reasons why you may not be able to add a movie:

* TMDb doesn't like special characters to be used when searching for movies through the API (which Radarr uses), so try searching a translated name, and/or without special characters.
* The movie hasn't been added to TMDb yet, follow their [guide](https://www.themoviedb.org/documentation/editing/movies) to get it added.

### Can all my movie files be stored in one folder?

Not yet and the reason is that Radarr is a fork of Sonarr, where every show has a folder. This limitation is a known pain point for many users, not only is there a [feature request](http://feathub.com/Radarr/Radarr/+29), but the developers have committed to it for the first release of Radarr.

### Can I update Radarr inside my Docker container?
You shouldn't, Docker containers are meant to be static and they should never update themselves internally. It is a primary philosophy of Docker. Database issues can be caused for Radarr if you upgrade your installation inside to the most recent nightly, then update the docker container itself which might downgrade to an older version.

Docker Images:
* [Linux|Server.io's](https://hub.docker.com/r/linuxserver/radarr/) tracks release.
* [hotio's](https://hub.docker.com/r/hotio/radarr/) tracks nightly.

### How can I view and edit the SQLite database?
Download and install [DB Browser for SQLite](http://sqlitebrowser.org/) and then open the `nzbdrone.db` which can be found in the [[AppData Directory]].