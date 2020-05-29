Radarr supports importing various lists of movies into your collection and can optionally add them to your monitored movies.

Be sure to mouseover the **?** icon on each Add List page to get help on the required information.

## CouchPotatoImport

Supports importing a wanted list and (optionally) the entire "Manage" movie list from a running CouchPotato instance. 

The API key can be found in Couchpotato under Settings > General > Show Advanced Settings

Turning off "Only Wanted" imports both the Wanted list and everything in the "Manage" list in CouchPotato.

## RSSImport

Radarr supports any RSS movie lists, with some presets already available.

**This method of adding IMDB lists is deprecated, please use [Radarr Lists](https://github.com/Radarr/Radarr/wiki/Supported-NetImports#radarrlists)**

For IMDB: 

* List ID is in the list's URL (http://rss.imdb.com/list/ **ls002448041** /) [Include the letters "ls"]
* User ID is in your profile URL (http://rss.imdb.com/user/ **ur12345678** /?ref_=nv_usr_prof_0) [Include the letters "ur"]

Note: IMDB's RSS feeds don't support large lists. If you have trouble importing a large list using the RSS method, use can  [import your IMDB lists into TMDB](https://github.com/Radarr/Radarr/wiki/Importing-IMDb-lists-into-TMDb) and use the TMDB List NetImport instead.

## StevenLuImport

Supports StevenLu's [popular-movies](https://github.com/sjlu/popular-movies) list. This list aggregates heuristics data from multiple sites (IMDB, TMDB, etc). 

The list itself is in JSON format here: https://s3.amazonaws.com/popular-movies/movies.json

Don't change that URL in Radarr unless you know what you're doing.

## StevenLuCompatible Api's

If you're looking for the most popular movies from IMDB aka the [moviemeter top 100](https://www.imdb.com/chart/moviemeter/), add a StenvenLu list and change the url to:

https://aapjeisbaas.nl/api/v1/popular-movies/imdb?fresh=True&max=20&rating=6&votes=50000

For more information and how to tweak this list to your liking check out [the project](https://gitlab.com/aapjeisbaas/popular-movies) on gitlab.


## TMDBImport

Supports importing from **[Theaters](https://www.themoviedb.org/movie/now-playing)**, **[Popular](https://www.themoviedb.org/movie)**, **[Top](https://www.themoviedb.org/movie/top-rated)**, **[Upcoming](https://www.themoviedb.org/movie/upcoming)** or a custom **List**.

Create a custom list by creating an account at https://www.themoviedb.org, then go to User Profile > Lists > New.

Once your list is created, the Public List ID is in the URL (https://www.themoviedb.org/list/ **12345** )

## Trakt List

Supports importing from the following Trakt lists:

* UserWatchList (https://trakt.tv/users/YOURUSERNAME/watchlist)
* UserWatchedList (found at https://trakt.tv/users/YOURUSERNAME/lists)
* UserCustomList (found at https://trakt.tv/users/YOURUSERNAME/lists)
<br><br>
* [Trending](https://trakt.tv/movies/trending)
* [Popular](https://trakt.tv/movies/popular)
* [Anticipated](https://trakt.tv/movies/anticipated)
* [BoxOffice](https://trakt.tv/movies/boxoffice)
* [TopWatchedByWeek](https://trakt.tv/movies/watched/weekly)
* [TopWatchedByMonth](https://trakt.tv/movies/watched/monthly)
* [TopWatchedByYear](https://trakt.tv/movies/watched/yearly)
* [TopWatchedByAllTime](https://trakt.tv/movies/watched/all)

## RadarrLists

These are lists powered by the Radarr API.

Generally every endpoint that produces a json list of movies from the Radarr API can be used.

### Currently supported endpoints

* **IMDB TOP 250**: /imdb/top250
* **IMDB Popular**: /imdb/popular[?limit=10] (The optional limit parameter allows you to control how many popular movies are returned.)
* **IMDB Userlists**: /imdb/list?listId=ls10923847/ or /imdb/list?listId=ur1236576 for watchlists.

### Additional Parameters to filter by
* revenue
* budget
* credit_type
* credit_department