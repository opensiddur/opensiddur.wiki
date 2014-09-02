This page describes the pre-release procedure to use before a completed milestone is tagged with a release number:

1. Clone a clean copy from git, assuming no read/write access
1. Follow the instructions in [[Building]] to build a new database
1. Start up the database and run:
    2. http://localhost:8080/exist/apps/opensiddur-tests/index.html - fix any failing tests or file issues
    2. http://localhost:8080/exist/restxq/api - Move around. Does it work?
    2. http://localhost:8080/exist/apps/opensiddur-demos/translit/index.html - Transliteration demo functioning?
1. Did we reach all goals?
    2. Yes: Great!
    2. No: Move unmet goals forward to a future release
1. Finalize goals for the next minor release
1. Write [[release notes]], announce on [opensiddur-tech] (http://groups.google.com/group/opensiddur-tech)
1. Update dev.jewishliturgy.org to the newest release
    1. Update [documentation] (http://dev.jewishliturgy.org/exist/apps/fundocs) to include all functions; done by: logging in as admin from the [dashboard] (http://dev.jewishliturgy.org/exist/apps/dashboard/index.html), installing the fundocs app, running it from the dashboard and pressing "Generate". If generate does not work, it can be updated by running the [reindex script] (http://dev.jewishliturgy.org/exist/apps/fundocs/modules/reindex.xql).