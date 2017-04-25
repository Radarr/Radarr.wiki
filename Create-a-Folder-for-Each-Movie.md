# Windows & Linux

## Filebot

[Filebot](http://www.filebot.net/) is a fantastic utility for getting your movies organized in a way that Radarr can successfully parse. You can download it free from their [SourceForge](https://sourceforge.net/projects/filebot/files/filebot/FileBot_4.7.9/) page, but there are also paid versions in the [Windows](https://www.microsoft.com/en-us/store/p/filebot/9nblggh52t9x?cid=filebot2) and [Apple](https://itunes.apple.com/us/app/filebot/id905384638?mt=12&uo=6&at=1l3vupy&ct=filebot2) stores. On Linux, your distribution of choice may have a package for it, like in [Arch's AUR package](https://aur.archlinux.org/packages/filebot/) or `.deb` files for Debian/Ubuntu from their [download page](http://www.filebot.net/#download). It has both a GUI and a CLI, so should satisfy almost everyone.

There is great help available, including their [format expressions](http://www.filebot.net/naming.html) page. My personal suggestion is to use something like `{ny}/{ny} [{dim[1] >= 720 ? 'Bluray' : 'DVD'}-{vf}]` which would yield `Movie (Year)/Movie (Year) [Bluray-1080p]` or `Movie (Year)/Movie (Year) [DVD-480p]` for example.

To keep this pattern for future movies, you should set:

Settings -> Media Management (Advanced Settings Shown) -> Movie Naming
* File: `{Movie CleanTitle} {(Release Year)} {Edition Tags} {[Quality Title]}`
* Folder: `{Movie CleanTitle} {(Release Year)}`

Note: You can replace the spaces above with `.` or `_` if you prefer that naming format.

# Windows

## Files 2 Folder
I used a program called [Files 2 Folder](http://skwire.dcmembers.com/fp/?page=files-2-folder) to make my movie library visible for import into Radarr, extract the zip to your computer and run the .exe as administrator, then click yes to add it to your right click menu. 

1. Browse to your movie folder 

2. Select all files and right click to bring up the menu

3. Press the files 2 folder option in the menu ![](https://i.imgur.com/Nda4kox.jpg)

4. Wait for the box to appear, ONLY CLICK THE SECOND OPTION ![](http://i.imgur.com/sUX7gj1.png)

5. Each movie will be in its' own folder. ![](https://i.imgur.com/iawRm8o.jpg)

# Linux

```sh
cd /path/to/your/movies/files/
find . -name "*.mkv" -exec sh -c 'mkdir "${1%.*}" ; mv "$1" "${1%.*}" ' _ {} \;
```
