Our server runs on Google Cloud Platform and requires Compute Engine and Cloud Storage for full functionality. The full set of running scripts are: [.travis.yml](https://github.com/opensiddur/opensiddur/blob/develop/.travis.yml), the script run on Travis CI and [setup/gcloud-startup-script.sh](https://github.com/opensiddur/opensiddur/blob/develop/setup/gcloud-startup-script.sh), the script run on each server.

The [encrypted values](https://docs.travis-ci.com/user/environment-variables/#defining-encrypted-variables-in-travisyml) and values that are installation-specific in the `.travis.yml` file are:
 * `SERVICE_ACCOUNT`: a Google Cloud Platform [service account](https://cloud.google.com/compute/docs/access/service-accounts) that has "Editor" privileges, including OS login.
* `ADMIN_PASSWORD` is the admin password of the database
* `DYN_EMAIL`, `DYN_USERNAME`, `DYN_PASSWORD` are used for automatic updates of the DNS name service. How to use this will depend on your DNS provider.
* `BACKUP_BUCKET_BASE` is the base name of a Google Cloud Storage bucket where backups will be stored. `-prod`, `-preprod` or `-feature` are appended, depending on the value of `BRANCH`. 

The encrypted `credentials.tar.gz` file contains the authentication credentials for the Google Cloud service account.

To make sure the database stays up to date, `master` builds will make a copy of the database from the previous `master` instance, `develop` and `feature` builds will copy the previous `develop` instance.