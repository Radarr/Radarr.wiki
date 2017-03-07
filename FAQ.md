### Why can't I add a new movie to Radarr?

Radarr uses themoviedb.org for movie information and images like fanart, banners and backgrounds. Generally, there are a few reasons why you may not be able to add a movie:

* TMDb doesn't like special characters to be used when searching for movies through the API (which Radarr uses), so try searching a translated name, and/or without special characters.
* The movie hasn't been added to TMDb yet, follow their [guide](https://www.themoviedb.org/documentation/editing/movies) to get it added.

### Can all my movie files be stored in one folder?

At this time, this isn't supported. The root of the reason is that Radarr is a fork of Sonarr, where every show has a folder. This limitation is known to be a pain point for many users and there is a [feature request](http://feathub.com/Radarr/Radarr/+29) to add support and the developers have it on their roadmap of things to implement.