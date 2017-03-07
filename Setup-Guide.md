# Help #
* [[Common Problems]]
* [[FAQ]]
* [Discord](https://discord.gg/AD3UP37)
* [Reddit](https://www.reddit.com/r/radarr)

# Settings #

## Media Management
**Movie Naming**
Perhaps you don't like the default movie file and folder naming format. This is where you can change that, except at the time this article was written, folder name changes aren't supported. The default movie file name is `{Movie Title} {(Release Year)}`, but personally I prefer `{Movie CleanTitle} {(Edition Tags)} {(Release Year)} {[Quality Title]}`.

![Movie Naming](http://i.imgur.com/tcpoQN0.png)
## Indexers
**Restrictions**

Maybe you want to make sure everything you get is either `(h|x)264`, `(h|x)265` or a `Remux`. Perhaps you think `YIFY` is low quality and never want one of their releases. Maybe you don't want to accidentally get a `3D` movie. The **Restrictions** area of Indexer settings is where you can configure this.
![Restrictions](http://i.imgur.com/lQobpKn.png)

## Folder Structure and Root Folders

* You need to set up Root Folders before anything else after you get Radarr running. You can do this by going to Add movies and Searching for any movie. Choose Add a different Path to configure your folders.

![Add a Root Folder](http://i.imgur.com/Qw0yKPj.png)

* Currently we only support movies in a **specific folder structure**:
  * **Valid Path**: `/path/to/movies/A Clockwork Orange (1971)/A Clockwork Orange (1971).mkv`
  * **Invalid Path**: `/path/to/movies/A Clockwork Orange (1971).mkv` _Planned to be supported_
  * **Invalid Path**: `/path/to/movies/C/A Clockwork Orange (1971)/A Clockwork Orange (1971).mkv`
  * **Invalid Path**: `/path/to/movies/R/A Clockwork Orange (1971)/A Clockwork Orange (1971).mkv`
  
* Folder renaming isn't working. _Planned to be supported_

* Subtitles and other files aren't moved with the movie. _Planned to be supported_

## Indexers

* We suggest if you aren't using any of the built in indexers OR want to use public trackers to try out Jackett, which supports over 150 public and private trackers out of the box. More information can be found over at their [GitHub Project](https://github.com/Jackett/Jackett).

* Cardigann is currently NOT supported by Radarr and won't be until they fix this issue [cardigann/#327](https://github.com/cardigann/cardigann/issues/327). Use (above) Jackett instead.

## Misc

* We use [The MovieDB](https://www.themoviedb.org) for gathering information. Sometimes a movie in IMDb is not TMDb, please help by contributing to TMDb and the movie will then show up in Radarr Movie Look up.
  * Additional ways to help are to correct any errors you may see, or add additional titles to movies.
