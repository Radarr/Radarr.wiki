If you're looking to trigger a custom script in your download client to tell Radarr when to update, you can find more details here. Scripts are added to Radarr via the *Connect* Settings page.

### Overview ###

Radarr can execute a custom script when new movies are imported or a series is renamed, depending on the which action occurred the parameters will be different. Parameters are passed to the script through environment variables (allowing for more flexibility in what we send to the script and not having to worry about a particular order). In all cases the Environment Variables Radarr sends will be prefixed with `Radarr` and converted to lowercase, the `Movie_Id` will appear as `radarr_movie_id`.

### Environment Variables ###

##### On Grab #####

| Environment Variable | Details |
|---|---|
| EventType | Grab|
| Movie_Id | Internal ID of the movie|
| Movie_Title| Title of the movie|
| Movie_ImdbId| imdb id for the movie |
| Release_Title | NZB/Torrent title |
| Release_Indexer | Indexer where the release was grabbed |
| Release_Size | Size of the release reported by the indexer |
| Release_ReleaseGroup | Release Group, will not be set if it is unknown |

##### On Download/On Upgrade #####

| Environment Variable | Details |
|---|---|
| EventType | Download |
| Movie_Id | Internal ID of the movie |
| Movie_Title | Title of the movie |
| Movie_Path | Full path to the movie |
| Movie_ImdbId | IMDB ID for the movie |
| MovieFile_Id | Internal ID of the movie file |
| MovieFile_RelativePath | Path to the movie file relative to the movie' path |
| MovieFile_Path | Full path to the movie file |
| MovieFile_Quality | Quality name from Radarr |
| MovieFile_QualityVersion | 1 is the default, 2 for proper, 3+ could be used for anime versions |
| MovieFile_ReleaseGroup | Release group, will not be set if it is unknown |
| MovieFile_SceneName | Original release name |
| MovieFile_SourcePath | Full path to the episode file that was imported |
| MovieFile_SourceFolder | Full path to the folder the episode file was imported from |

##### On Rename #####

| Environment Variable | Details |
|---|---|
| EventType | Rename |
| Movie_Id | Internal ID of the movie |
| Movie_Title | Title of the movie |
| Movie_Path | Full path to the movie |
| Movie_TvdbId | TVDB ID for the movie |

### Specific usage tips ###
#### PHP ####
The information from Radarr will not be added to $_ENV as one might expect but should be included in the [$_SERVER variable](https://secure.php.net/manual/en/reserved.variables.server.php). A sample script to use this information to convert a file can be found [here](https://gist.github.com/karbowiak/7fb38d346e368edc9d1a).
#### PowerShell ####
Sample script using the Radarr environment variables to create EDL files for all episodes is [here](https://gist.github.com/RedsGT/e1b5f28e7b5b81e1e45378151e73ba5c).  

Sample script to have Plex scan destination folder only (not the entire library)
```
# This script will add the movie to plex and scan the destination folder (it will not scan the entire library)
# C:\Windows\system32\WindowsPowerShell\v1.0\powershell.exe\PowerShell.exe -ExecutionPolicy Bypass "C:\Users\Down\Desktop\Server\radarrcustom.ps1"

Set-ExecutionPolicy Unrestricted 
$moviefile_path = $env:radarr_movie_path
$movie_path = $env:radarr_movie_path
$moviefile_path = Split-path -path $moviefile_path

#set your plex library ID
$libraryid = 0

#If you have multiple root folders and library IDs you can set them like so
If ($movie_path -like '*Movies Release\*' ) { $libraryid = 19 } 

#set location of the plex scanner executable
$exe = "C:\Program Files (x86)\Plex\Plex Media Server\Plex Media Scanner.exe"
&$exe --scan --refresh --section $libraryid --directory $movie_path

#set location of log file
write-output $moviefile_path $movie_path | add-content C:\Users\Server\Desktop\radarimport.txt
```
#### Reverse Symlinking ####
When using private trackers, it is imperitive to continue seeding. By using this script `on Download` and `on Upgrade` moves the media to your root movie folder as set in Radarr, and will create a symlink in the original download location so you can continue to seed.

Symlinking is preferable over hardlinking in most cases as the root movie folder can be on a seperate drive or nfs mount, where hardlinks are impossible.
```
sh
#!/bin/bash

PERMPATH="$radarr_moviefile_path"
LINKPATH="$radarr_moviefile_sourcepath"
if [ -f "$LINKPATH" ];
then
        sleep 1
else
        exit 1
fi
ORIGFILESIZE=$(stat -c%s "$LINKPATH")
PERMFILESIZE=$(stat -c%s "$PERMPATH")

sleep 30
while [ $PERMFILESIZE != $ORIGFILESIZE ]
do
        sleep 60
        PERMFILESIZE=$(stat -c%s "$PERMPATH")
done
if [ $PERMFILESIZE == $ORIGFILESIZE ]
then
        rm "$LINKPATH"
        ln -s "$PERMPATH" "$LINKPATH"
fi
```