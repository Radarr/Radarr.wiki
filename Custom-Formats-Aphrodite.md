# Summary

Custom formats have been reworked significantly in Aphrodite.  They are now calculated on-the-fly instead of being stored in the database, so they update as soon as you change the definitions.

## Conditions
A custom format in v2 was made up of one or more Format Tags, defined using a special string format.  These are replaced by 'Conditions' in Aphrodite which are specified in the UI.

All conditions have two possible modifiers:
- **Negate** means that the match is inverted, so the condition is satisfied if and only if the non-negated condition is not satisfied
- **Required** means that this condition must be satisfied for the custom format to apply.  If a custom format has multiple conditions of the same type then only one needs to match for the custom format to apply.  Enabling this option means that in addition this specific condition must be satisfied for the custom format to apply.

More details on some of the conditions below:

## Release Title
Replaces the 'Custom' format tag from v0.2.  This is a regular expression matched against the release title and, after download, the filename on disk

## Edition
Replaces the 'Editon' format tag from v0.2.  This is a regular expression that matches against what Radarr parses as the movie edition (eg. Director's cut, Extended, etc)