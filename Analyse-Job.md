*Purpose*: Analyse given projects and create a release pipeline for one of them

*How*: 
1. provide folder with projects (e.g. checkout from a repo)
2. call `Main` with command `json`
3. publish the resulting release plan
4. create a link to the corresponding pipeline using the published release plan

ℹ️ dep-graph-releaser does not come with a jenkins plugin which specifies the job. The reason for this is that the circumstances and the context is most likely very specific and differs in detail per use case. Hence we would need to provide a job which is so flexible and complex but most likely would still not be complete. Due to this reasons we provide a template which shall be adopted to ones needs.
<hr/>

You can either use the `jenkins.pom` (part of the ...-resources.jar => see [[Jenkins Server|Jenkins Server]]) to trigger Main with command `json`(with the advantage that maven deals with dependency resolution/caching etc.) 

or you can use the distribution [zip](https://dl.bintray.com/loewenfels/oss/ch/loewenfels/dep-graph-releaser-runner/) (chose version and then *.zip) which contains all necessary libraries as well as a `.bat` and an `.sh` file (see [[Commands|Commands#console]])

<hr/>      
Following an excerpt of the pipeline script we are using (notice that we assume it is running on a linux machine).

```kotlin
if ("$groupId:$artifactId" ==~ params.disableReleaseFor) {
   error "You have to adjust the parameter disableReleaseFor ==> currently it would disable the root project as well which does not make sense." +
    "\nroot project: $groupId:$artifactId " +
    "\ndisableReleaseFor: ${params.disableReleaseFor}"
}

def host = "https://${getJenkinsMaster()}"

stage('checkout') {
   //TODO checkout projects from your repo
}

stage('fetch pom-runner') {
    def jenkinsPom = 'jenkins.pom'
    sh "rm $jenkinsPom 2> /dev/null || true" // we ignore
    sh "wget $host/userContent/dep-graph-releaser/$jenkinsPom"
}
			
stage('analyse') {
	def mvnHome = tool 'maven-3.5'
	sh "'$mvnHome/bin/mvn' -f=jenkins.pom exec:java@json" +
		" -DgId=$groupId" +
		" -DaId=$artifactId" +
		" -Ddir=./" +
		" -Djson=./release-${BUILD_NUMBER}.json" +
		" -DupdateDependencyJob=dgr-updater" +
		" -DdryRunJob=dgr-dry-run" +
		" -DremoteRegex=\"(?!ch\.loewenfels:test).*#https://buildsystem.loewenfels.ch/jenkins\"" + //all jobs but the project with identifier ch.loewenfels:test are released on a remote jenkins instance
		" -DrelativePathExcludeProjectsRegex=\"[^/]+/[^/]+/.+\"" +
		" -DrelativePathToGitRepoRegex=\"^(.*)/\\\$\"" +
		" -DrelativePathToGitRepoReplacement=\"ssh://repoDomain/\\\$1\"" +
		" -DregexParams=\".*#branch.name=master\"" + //param is passed to all projects
		" -DdisableRegex=\"${params.disableReleaseFor}\"" + 
		" -DjobMapping=\""+
			"ch.loewenfels:loepa-pom=loepa-parent|" +
			"com.jaxlion:jaxlion-login-modules=jaxlion-login-module|" +
			"ch.loewenfels.depgraph:dgr-1=apnoea-test-1|" +
			"ch.loewenfels.depgraph:dgr-2=apnoea-test-2|" +
			"ch.loewenfels.depgraph:dgr-3=apnoea-test-3|" +
			"ch.loewenfels.depgraph:dgr-4=apnoea-test-4|" +
			"ch.loewenfels.depgraph:dgr-5=apnoea-test-5" +
		"\""
}

stage('link') {
    archiveArtifacts artifacts: fileName, fingerprint: true
    def url = getPipelineUrl(host, fileName)
    //images which can be used https://github.com/jenkinsci/jenkins/tree/master/war/src/main/webapp/images/16x16
    manager.addBadge("text.gif", "Pipeline", url)
    //images which can be used https://github.com/jenkinsci/jenkins/blob/master/war/src/main/webapp/images/48x48
    manager.createSummary("document.gif").appendText("<h2><a href=\"$url\">Pipeline</a></h2>", false, false, false, "blue")
}

stage('cleanup') {
    sh "rm $fileName"
}

String getJenkinsMaster() {
    return env.BUILD_URL.split('/')[2]
}

String getPipelineUrl(String host, String fileName) {
    return "$host/userContent/dep-graph-releaser/index.html#../../job/${JOB_NAME}/${BUILD_NUMBER}/artifact/$fileName&publishJob=job/dgr-publisher"
}
```    