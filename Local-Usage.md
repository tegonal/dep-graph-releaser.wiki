# Set up
You have to clone the repo in order to use dep-graph-releaser locally. 

# Analyse projects

Add the projects you want to analyse to the folder `repos` (in the root of the project directory) and run the following gradle command from the root project folder (we use `gr` instead of `gradlew`):
````
gr html -PmvnIds=group.id:artifact.id
````
This creates a `release.json` and a `index.html` in the folder `rootFolder/build/html` for the project `group.id1:artifact.id1` as root project. In case you have more than one (independent) root project, then you can append them to `mvnIds` by separating them with `;`. For instance, `mvnIds="group.id1:artifact.id1;group.id2:artifact.id2"`

ℹ️ Notice, the task is clever and does not regenerate the html if nothing has changed in the code 
(the gradle task is mainly there to ease development, 
using `repos` as input of the task takes too much time depending on the number of projects you have).
Thus, if you add another project to the `repos` folder and want to rerun the task, then call `cleanJson` first. 

You need to start a local server if you want to have a look at `index.html`. This is necessary since the `index.html` wants to include a javascript file and your browser forbids that to protect you from XSS attacks.  
You can use `gr server` to start a lightweight local server serving `index.html` and other resources. <br/>
Navigate to [http://localhost:8085/index.html#./release.json](http://localhost:8085/index.html#./release.json) or adjust `#./release.json` in case your release.json is at another place.

The pipeline looks similar to the following (needless to say with your projects and not with this dummy projects) except that almost all buttons are disabled.

![pipeline](https://loewenfels.github.io/dep-graph-releaser/pipeline.png "generated pipeline")

This is due to the fact, that we did not yet specify a Jenkins URL and thus we cannot _Save_ nor _Start Release_ but you can already use the simulation _Explore Release Order_ 

You can try out the example yourself right now, without any setup 😃 
Visit: [https://loewenfels.github.io/dep-graph-releaser/#./release.json](https://loewenfels.github.io/dep-graph-releaser/#./release.json) and click on the _Explore Release Order_ button.

Specify a publishJob url is as simple as adding `&publishJob=URL` to the current url and replace URL with the url to the Jenkins jobs responsible to publish modified release.json (see [[Jenkins Server|Jenkins Server]] for furhter details). In case something is not setup properly, then you will see an error message in the middle. If everything worked, then you will see the pipeline again and if you are logged in, you will see the green protection shield as in the image above.

Have a look at [[Pipeline|Pipeline]] for more information about the features of the pipeline.