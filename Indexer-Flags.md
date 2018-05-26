Torrent Indexers sometimes have torrents that, while they contain the same video, have other attributes that differentiate them. In Radarr, these are called Indexer Flags and you can do some cool stuff with them. See the table below, for a list of available flags and what they signify.

# Uses

Indexer Flags can be used for multiple things in Radarr. Under Settings -> Indexers, you can e.g. specify that all releases with any indexer flag is preferred. This is useful, if you occasionally want to download a golden popcorn release over a normal encode.

If you want more control over indexer flags, there are two other options:

### 1. Required Flags
In your indexer settings, you can specify, what exact flags are required, for a release to be downloaded for this indexer. This allows you to have a strict indexer only download freeleech torrents as an example. To require an indexer flag, look at the table below, take the flag name and put it in the corresponding field in your indexer's settings.

### 2. Custom Formats
Indexer Flags can be used as Format Tags in a Custom Format. Check out the [Custom Formats Wikipage](Custom-Formats) for more information.

# Supported Flags

| Flag Name | Symbol | Description |
|---|---|---|
| G_Freeleech | ⬇⬇ | Sometimes, torrent sites set a torrent to be freeleech. This means, that the download of this torrent will not count towards your download quota or ratio. This is really useful, if you do not have the best ratio yet. |
| G_Halfleech | ⇩⇩ | Similar to G_Freeleech, G_Halfleech signifies that only half of the size of this torrent will count towards your download quota or ratio. |
| G_DoubleUpload | ⬆ | Similar to G_Freeleech, G_DoubleUpload signifies that any amount of data you upload via seeding is counted twice towards your upload quota and ratio. This is very useful, if you want to build up a ratio buffer. |
| PTP_Golden | 🌟 | On PassThePopcorn, some torrents are given the Golden tag, when they meet certain encoding standards. These are usually the best encodes, with almost no perceptible quality loss. You can learn more on their wiki page. |
| PTP_Approved | ✔ | On PassThePopcorn, some torrents are approved, when they meet the minimum standards for encoding (e.g. no low bitrates). See their wiki for more information. |
| HDB_Internal | 🚪 | Releases on HDBits receive this tag, when the release was uploaded by one of the release groups of HDBits themselves. |
| AHD_Internal | 🚪 | Releases on Awesome HD receive this tag, when the release was uploaded by one of the release groups of Awesome HD themselves.  |
| G_Scene | ☠ | This flag is applied to releases that are reported to be from a scene release group by your indexer. |
| G_Freeleech75 | ⇩⬇ | Similar to G_Freeleech, G_Freeleech75 signifies that only 25% of the size of this torrent will count towards your download quota or ratio. |
| G_Freeleech25 | ⇩ | Similar to G_Freeleech, G_Freeleech25 signifies that only 75% of the size of this torrent will count towards your download quota or ratio. |