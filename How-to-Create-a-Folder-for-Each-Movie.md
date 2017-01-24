# Windows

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
