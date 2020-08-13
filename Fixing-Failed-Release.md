_NB: In order to re-run a failed release you need to make sure you can log in to both [Travis](https://travis-ci.org/github/CJSCommonPlatform) and [Bintray](https://bintray.com/cjscommonplatform) using your github credentials. If you do not have the required permissions, please ask one of the owners to give them to you_

### 1: Delete any artifacts of the failed build from Bintray 
* Navigate the [Maven Releases page of Bintray](https://bintray.com/cjscommonplatform/maven-releases/microservice_framework) and select the release version that failed
* Click the 'Edit' button at the top of the page (if you can't see the button you'll need to log in first)
* At the bottom of the Edit page there is a red button 'Delete Version': click this. The actual delete take a while so don't panic if the page seems stuck and nothing happens
* Check the versions page and the bad version should now have gone

### 2: Remove the release and tag from github
* Go to the [releases page of GitHub](https://github.com/CJSCommonPlatform/microservice-framework/releases). This can also be found as a link on the right hand side of the root project page
* Click the name of the release you want to remove
* On the page that opens click the `Delete` button
* Go back to the releases page of GitHub. You should still see the name of your release but not properly formatted. Click the name
* Click 'Delete tag'

### 3: Re-run the release
* If you did not run the original release from your machine there is nothing to do. Just follow the original release steps [here](https://github.com/CJSCommonPlatform/microservice-framework/wiki/Release-Process)
* If you did run the original release then all you need to do is, in the root of the project, run 'git push --tags'. This will push the tag back to GitHub and fire the release process again