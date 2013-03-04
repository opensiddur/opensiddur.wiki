This page describes the pre-release procedure to use before a completed milestone is tagged with a release number:

1. Clone a clean copy from git, assuming no read/write access
1. Follow the instructions in [[Building]] to build a new database
1. Start up the database and run:
    2. http://localhost:8080/code/queries/pre-release-testing.xql - fix any failing tests or file issues
    2. http://localhost:8080/api - Move around. Does it work?
    2. http://localhost:8080/code/apps/translit/translit.xql - Transliteration demo functioning?
1. Did we reach all goals?
    2. Yes: Great!
    2. No: Move unmet goals forward to a future release
1. Finalize goals for the next minor release
1. Write [[release notes]], announce on [opensiddur-tech] (http://groups.google.com/group/opensiddur-tech)
1. Update dev.jewishliturgy.org to the newest release
    1. Update documentation (http://dev.jewishliturgy.org/apps/fundocs) to include all functions; done from the dashboard (http://dev.jewishliturgy.org/apps/dashboard/index.html)