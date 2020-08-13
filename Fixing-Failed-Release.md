_NB: In order to re-run a failed release you need to make sure you can log in to both [Travis](https://travis-ci.org/github/CJSCommonPlatform) and [Bintray](https://bintray.com/cjscommonplatform) using your github credentials. If you do not have the required permissions, please ask one of the owners to give them to you_

### 1: Delete any artifacts of the failed build from Bintray 
* Navigate the [Maven Releases page of Bintray](https://bintray.com/cjscommonplatform/maven-releases/microservice_framework) and select the release version that failed
* Click the 'Edit' button at the top of the page (if you can't see the button you'll need to log in first)
* At the bottom of the Edit page there is a red button 'Delete Version': click this. The actual delete take a while so don't panic if the page seems stuck and nothing happens
* Check the versions page and the bad version should now have gone