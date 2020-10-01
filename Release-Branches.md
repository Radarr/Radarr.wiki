- **develop (Default/Stable):** It has been tested by users on nightly branch and it's not known to have any major issues. This is currently v0.2. This version is end of life and no longer receiving updates


- **nightly (Nightly):** The bleeding edge. Released as soon as code is committed and passed all automated tests. ***Use this branch only if you know what you are doing and are willing to get your hands dirty to recover a failed update.*** This is currently v3. Once you upgrade to v3 you cannot go back to v0.2


## How to change your branch ##

#### For Built-In Updater ####

1. Go to Settings and then the General tab and show advanced settings (use the toggle by the save button).

2. Under the Development section change the branch name to `develop` or `nightly`

3. Save

_This will not install the bits from that branch immediately, it will happen during the next update._

## Installing a newer version ##

1. Go to System and then the Updates tab

2. Newer versions that are not yet installed will have an update button next to them, clicking that button will install the update.

## Can I switch from nightly back to develop? ##
No, significant database migrations have been made which mean you should make a backup of your v0.2 database if you want to go back.
