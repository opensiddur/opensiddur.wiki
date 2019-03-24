This page describes the pre-release procedure to use before a completed milestone is tagged with a release number:

1. Merge all features into the `develop` branch. 
1. Make sure all tests pass and the server is functioning:
1. Start up the database and run:
    2. https://db-dev.jewishliturgy.org/api - Move around. Does it work?
    2. https://db-dev.jewishliturgy.org/exist/apps/opensiddur-demos/translit/index.html - Transliteration demo functioning?
1. Did we reach all goals?
    2. Yes: Great!
    2. No: Move unmet goals forward to a future release
1. Finalize goals for the next minor release
1. Write [[release notes]], announce on [opensiddur-tech] (http://groups.google.com/group/opensiddur-tech)
1. Release to `master` branch (using `git flow release start/finish`), including a version number update.