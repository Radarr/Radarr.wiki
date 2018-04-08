# Table of Contents

### [1. Custom Formats](#custom-formats)
### [2. Quality Tags](#quality-tags)
### [3. Matching](#matching)
### [4. Examples](#examples)

# Custom Formats

Custom formats are a way for you to create your own "Qualities". They work very similar to existing qualities:
* Releases and Files are parsed like always. However, now Radarr also checks, if one of your custom formats is a better match and uses that instead of an existing quality.
* You can change the name of your custom format
* You can set the minimum and maximum size of your custom format

A custom format has 2 parts:
* **Parent:** The parent is used as a safeguard. It describes which quality is most similar to a custom format. If you want to create a custom format for directors cut for example, you would probably make a custom Remux-1080p format and set the parent to be Remux-1080p. The parent must be an existing quality!
* **Quality Tags:** These tags describe how Radarr tries to match a release or file. When parsing a release or filename, Radarr will go through all existing qualities and custom formats. It will then assign whichever quality or format has the most matching quality tags. For more information on how exactly quality tags match, see [Quality Tags](#quality-tags) and [Matching](#matching).

# Quality Tags

A Quality Tag consists of three parts: The Tag Prefix, the Tag Modifier (optional) and the Tag Value.

Format: PREFIX_MODIFIER_VALUE or PREFIX_VALUE

The Prefix determines what kind of Quality Tag this is and against what it matches.

The Modifier changes how the matching occurs.

The Value is used for the matching.

## Quality Tag Types

| Name | Tag Prefix | Possible Values / Examples | Notes |
|-------|-----------|------|---|
|Source|S_|S_WORKPRINT, TODO add all final values here | This tag is matched against the source where a release was ripped from. |
| Resolution | R_ | R_480, R_576, R_720, R_1080, R_2160 | This tag is matched against the resolution parsed from either the release name or media info (if available) |
| Modifier | M_ | M_SCREENER, M_REMUX, M_BRDISK, TODO add all final values here | This tag is matched against any modifiers Radarr may parse, such as whether the release is a remux or a full bluray disk. |
| Language | L_ | L_English, L_German, etc. | This tag is matched against any language(s) Radarr parses. All languages previously selectable in profiles work here. |
| Indexer Flags | I_ | I_GFreeleech, I_GHalfleech, TODO add all final values here | This tag is matched against any Indexer Flags Radarr may parse. |
| Edition | E_ | E_Director, E_theatrical, E_EXTENDED, ... | This tag is matched against any Editions Radarr may parse. You can put any value after E_ and Radarr will try to match that against what it parsed (case-insensitive). |
| Custom | C_ | C_Surround, C_YIFI, C_-Framestor, C_h264, ... | This tag is matched against the whole release name (case-insensitve). You can put any value after C_. |

## Quality Tag Modifiers

| Name | Abbreviation | Notes |
|---|---|---|
| Regex | R | Is only useful for Edition and Custom Quality Tags. Makes it, that Radarr parses the value of the Quality Tag as a Regex and uses the Regex for matching. |
| Negate | N | Negates the Quality Tag, i.e. when it normally matches it won't and when it normally wouldn't match it does. |
| Required | RE | Makes the Quality Tag strongly required. More on that later. |
| Word Matching | W | Makes the Quality Tag only match full words, e.g. C_W_3D would match Movie.3D.1080p, but not Movie3d.1080p. (Only really useful for edition or custom tags. Would be the same as making a \\bword\\b regex.) |


## Quality Tags Examples

| Example of Tag | Example Release Name | Matching | Does it Match? |
|---|---|---|---|
| S_BLURAY | Prometheus.2012.Bluray.1080p | S_BLURAY == S_BLURAY | YES |
| S_WEBDL | Prometheus.2012.Bluray.1080p | S_BLURAY == S_WEBDL | NO |
| S_N_WEBDL | Prometheus.2012.Bluray.1080p | S_BLURAY != S_WEBDL | YES |
| R_1080 | Prometheus.2012.Bluray.1080p | R_1080 == R_1080 | YES |
| R_576 | Prometheus.2012.Bluray.1080p | R_1080 == R_576 | NO |
| M_REMUX | Prometheus.2012.Bluray.1080p | M_NONE == M_REMUX | NO |
| M_REMUX | Prometheus.2012.Bluray.Remux.1080p | M_REMUX == M_REMUX | YES |
| L_English | Prometheus.2012.Bluray.1080p | [L_English] contains L_English | YES |
| L_French | Prometheus.2012.Bluray.MULTI.FRENCH.ENGLISH.1080p | [L_English, L_French] contains L_French | YES |

# Matching
How does Radarr decide which quality or custom format to use?

First of all, all existing qualities also have quality tags, though they cannot be edited for safety reasons. Now Radarr uses the following steps to find the best matching quality or custom format:
1. Go through each quality & custom format and find out which quality tags match and which don't
2. Discard all qualities & custom formats, where an absolutely required quality tag (_RE_) does not match
3. Discard all qualities & custom formats, where at least one quality tag of a type is present and none of the tags of this type match. Examples:
    * S_Bluray (NO MATCH), R_1080 (MATCH) Will be discarded, since a source tag is present, but none of the source tags match
    * S_Bluray (NO MATCH), S_WEBDL (MATCH), R_1080 (MATCH) Will not be discarded, since at least one of the source tags matches
4. Find quality or custom format with the most matching tags
    * **Note:** If there are more than one found, Radarr chooses the one, where the size of the quality or format matches the one of the release or file best.
    * Example: WEBDL-1080p (0GB<20GB) and Custom WEBDL-1080p (5GB<10GB). Both have the same tags. If the release has a size of 15 GB, Radarr will choose the WEBDL-1080p quality. If the release has a size of 7GB Radarr will choose the Custom WEBDL-1080p format. If the release has a size of 30GB Radarr will choose the WEBDL-1080p quality.
    * This allows you to prefer smaller or larger releases and even upgrade to them. See full examples below.

# Examples
Below you can find a list of examples, ranging from simple custom formats to multiple custom formats with recommendations for your profile, allowing practically any workflow to be fully automated.

