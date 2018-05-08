This page shall demonstrate how a workflow usually looks like when you use dep-graph-releaser for the purpose of releasing. It can easily be adopted for other tasks involving the dep-graph-releaser.

# Overview

![Workflow](http://loewenfels.github.io/dep-graph-releaser/workflow.png)

Roughly speaking the workflow looks as shown in the above picture. 
1. A user somehow runs the [[command|Commands]] `json` with the required arguments
2. Poms are analysed using [pom-explorer](https://github.com/ltearno/pom-explorer)
3. A release plan is created based on the resulting graph of the analysis
4. The release plan is then serialized using [moshi](https://github.com/square/moshi)
5. The resulting `release.json` can then be displayed in the browser (have a look at the [online example](https://loewenfels.github.io/dep-graph-releaser/#./release.json)), e.g. by hosting it on your [[Jenkins Server|Jenkins Server]] or by starting a local server and serving the files.  
  => we are using [kotlinx.html](https://github.com/Kotlin/kotlinx.html) to set up the Gui via javascript (KotlinJS)
6. A user can now make modifications if necessary (like change a release version, deactivate a release etc.)
7. Modifications need to be saved before one can continue (see section below how the save process works)
8. Once the user desides everything is fine and the release process can be started, she clicks on the corresponding button. 
9. We execute now different jobs based on the given release plan, `release.json` respectively, using Javascript. 
10. Once we have completed all commands for a projet or in other words we have released it, we release the dependent projects.
11. This goes on until all projects are released

# Saving
From the point of displaying the [[Pipeline|Pipeline]] in the browser, everything is just HTML/CSS/Javascript and accordingly you only see modifications locally and saving involves more than downloading the changed `release.json`
We currently use a Jenkins Job to publish changes. The process look as follows:

![Save Process](http://loewenfels.github.io/dep-graph-releaser/save.png)

1. A user clicks on the Save button (or the program initiates a save action). 
2. Made changes are applied to the release plan and it is serialized back to a `release.json`
   => this json is sent to jenkins job which was established to publish changed `release.json`(see [[Jenkins Server|Jenkins Server]] point 7). For this we use a `JobExecutor` which was shown as single box in the [Overview](#overview). Here we will have a deeper look into it.
3. Executing a job starts with [issueing a crumb](https://wiki.jenkins.io/display/JENKINS/Remote+access+API#RemoteaccessAPI-RemoteAPIandsecurity) where we use the users API Token which we retrieved already earlier
4. The publish job is triggered where the serialized json is passed as parameter
5. We have to wait until the queued job is actually executed by Jenkins
6. And again we wait until the publish jobs ends
7. We show the result of the job to the user (save successful or error reporting)