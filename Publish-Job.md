*Purpose*: publish a modified release plan (a release.json) - serves as storage API

*How*: 
1. define job with parameter `json` to which dep-graph-releaser can pass a modified release plan
3. publish the release.json
4. create a link to the corresponding pipeline
<hr/>

ℹ️ dep-graph-releaser does not come with a jenkins plugin which specifies the job. We could do that and a contribution is welcome. Yet, copying the template below and being able to customise if necessary is also appealing.
<hr/>

Following an excerpt of our jenkins pipeline script (notice that we assume it is running on a linux machine).

```kotlin
properties([parameters([
    text(name: 'json', description: 'the content of the release.json file to publish'),
    string(name: 'fileName', description: 'The name under which the release-file shall be published without extension. E.g. <code style="color:#666">release-2</code>.You can leave it empty in which case <code style="color:#666">release-${BUILD_NUMBER}</code> will be used'),
])])


currentBuild.displayName = "#${BUILD_NUMBER} ${params.fileName}"
def fileName = (params.fileName ?: "release-${BUILD_NUMBER}") + ".json"

node('dgr') {
    def host = "https://${getJenkinsMaster()}"
    
    stage('archive') {
        writeFile file: fileName, text: params.json, encoding: "UTF-8"
        archiveArtifacts artifacts: fileName, fingerprint: true
        def url = getPipelineUrl(host, fileName)
        //images which can be used https://github.com/jenkinsci/jenkins/tree/master/war/src/main/webapp/images/16x16
        manager.addBadge("text.gif", "Pipeline", url)
        //images which can be used https://github.com/jenkinsci/jenkins/blob/master/war/src/main/webapp/images/48x48
        manager.createSummary("document.gif").appendText("<h2><a href=\"$url\">Pipeline</a></h2>", false, false, false, "blue")
    }

    withEnv(["json="]) { //hack so that we do not pass all arguments to linux (which would be too long)
        stage('cleanup') {
            sh "rm $fileName"
        }
    }
}

String getJenkinsMaster() {
    return env.BUILD_URL.split('/')[2]
}

String getPipelineUrl(String host, String fileName) {
    return "$host/userContent/dep-graph-releaser/index.html#../../job/${JOB_NAME}/${BUILD_NUMBER}/artifact/$fileName&publishJob=job/dgr-publisher"
}
```