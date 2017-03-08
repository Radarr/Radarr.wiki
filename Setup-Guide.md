# Help #
* [[Common Problems]]
* [[FAQ]]
* [Discord](https://discord.gg/AD3UP37)
* [Reddit](https://www.reddit.com/r/radarr)

# Settings #

## Profiles
**Preferred Tags**

If you'd like to give a little more weight to a release without *requiring* it, this setting in each specific profile is for you. For example, you might *prefer* releases with `TrueHD` or `DTS-HD` to get the best audio, but it is okay to grab a release that doesn't have this support.
![Preferred Tags](http://i.imgur.com/RkmtHib.png)

## Media Management
**Movie Naming**

Perhaps you don't like the default movie file and folder naming format. This is where you can change that, except at the time this article was written, folder name changes aren't supported. The default movie file name is `{Movie Title} {(Release Year)}`, but personally I prefer `{Movie CleanTitle} {(Edition Tags)} {(Release Year)} {[Quality Title]}`. The [[Sorting and Renaming]] article has more useful details for this setting.
![Movie Naming](http://i.imgur.com/tcpoQN0.png)

## Indexers
**Restrictions**

Maybe you want to make sure everything you get is either `(h|x)264`, `(h|x)265` or a `Remux`. Perhaps you think `YIFY` is low quality and never want one of their releases. Maybe you don't want to accidentally get a `3D` movie. The **Restrictions** area of Indexer settings is where you can configure this.
![Restrictions](http://i.imgur.com/lQobpKn.png)

* For torrent indexers, [Jackett](https://github.com/Jackett/Jackett) is an excellent solution because it provides both RSS and search for a huge number of both public and private trackers. Radarr has built in support for a small number of torrent indexers, but some of them may not allow searching.

* Cardigann is currently NOT supported by Radarr and won't be until they fix this issue [cardigann/#327](https://github.com/cardigann/cardigann/issues/327).

## Download Client
**Completed Download Handling**

You want to enable this and you *don't* want to use the Drone Factory option. This lets Radarr work with the downloader to figure out when a download succeeds or fails as well as the path to the downloaded file. The `0` in the interval disables it and you *really really* don't want the folder setting to point at the same folder your downloader(s) point to.
![Completed Download Handling](http://i.imgur.com/sMHzCIm.png)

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
## Misc

* We use [The MovieDB](https://www.themoviedb.org) for gathering information. Sometimes a movie in IMDb is not TMDb, please help by contributing to TMDb and the movie will then show up in Radarr Movie Look up.
  * Additional ways to help are to correct any errors you may see, or add additional titles to movies.
