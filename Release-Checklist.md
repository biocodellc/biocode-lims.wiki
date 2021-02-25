1. Check version number has been incremented in BiocodePlugin.java, release_notes.txt, and build.gradle has been updated
1. Make sure minimum API version is correct
1. Check readme is up to date
1. Build the plugin using ```./gradlew createPlugin``` or ```./gradlew quickCreatePlugin```
1. Create a release on GitHub and upload the gplugin, stored in ```/build/distributions/BiocodePlugin_3_0_15.gplugin``` as an attached asset (GitHub will automatically tag the code)
1. Update PluginVersions.xml and then upload it (location TBD)
1. Merge the release branch into master and develop.  If release notes and version number are overridden in the develop branch by the merge you will have to restore them.
1. Update version number for next release in the release branch.  This should be done only after merging the branch into master.