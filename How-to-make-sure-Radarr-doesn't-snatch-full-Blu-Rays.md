# How to make sure Radarr doesn't snatch full Blu-Rays (ISO/BDMV)

Radarr has issues in separating full BluRays from BluRay-RIPs,
after some research and testing, I found a way to solve this issue.
To make this work, we need to make use of Custom Formats,
and make sure the profile used is utilizing it.

------

## Custom Formats

`Navigate to Settings => Custom Formats`

![](https://github.com/TRaSH-/Tutorials-FAQ/blob/master/Radarr/images/image-20191027165122728.png)

Then, click on ![](https://github.com/TRaSH-/Tutorials-FAQ/raw/master/Radarr/images/image-20191027165508102.png)  to add a new Custom Format.

On the new popup at the bottom, under `Advanced`, click on `Custom`

![](https://github.com/TRaSH-/Tutorials-FAQ/raw/master/Radarr/images/image-20191027165328556.png)

A new popup will appear.

Enter the following info:

`Name` => `BR-DISK`

`Format Tags` => `C_RXRQ_(AVC|VC-1|HEVC)` `M_N_REMUX` `S_N_WEBDL`

![](https://github.com/TRaSH-/Tutorials-FAQ/raw/master/Radarr/images/image-20191027165733789.png)

**!!! NOTE: make sure the 3 tags are entered separately !!!**

## Quality Profiles

Then, go to your used profiles.
Scroll down to the bottom where you see Custom Formats.

Make sure you **uncheck** your newly created Custom Profile `BR-DISK`

![](https://github.com/TRaSH-/Tutorials-FAQ/raw/master/Radarr/images/image-20191027170313598.png)


Make sure to do that with all your used Quality Profiles.

## Aphrodite
`Navigate to Settings => Custom Formats`

![](https://i.postimg.cc/3JcH5Y1P/image.png)

Then, click on ![](https://i.postimg.cc/HW6qXdqV/image.png)  to add a new Custom Format.

A new popup will appear.

Enter the following info:

`Name` => `BR-DISK`

`Conditions` => `Release Title => Custom => Name = _YourChoice_ & Regular Expression
 = (AVC|VC-1|HEVC) & Required = True` `Conditions => Quality Modifier => Name = _YourChoice_ & Quality Modifier = Remux & Negate = True` `Conditions => Source => Name = _YourChoice_ & Source = WebDL & Negate = True`

## Quality Profiles

Then, go to your used profiles.
Scroll down to the bottom where you see Custom Formats.

Set the 'BR-DISK' custom score to '-1'.

![](https://i.postimg.cc/bNb4MkG2/image.png)


Make sure to do that with all your used Quality Profiles.