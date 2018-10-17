*Purpose*: Analyse given projects and create a release pipeline for one of them

*How*: 
1. provide folder with projects (e.g. checkout from a repo)
2. call `Main` with command `json`
3. publish the resulting release plan
4. create a link to the corresponding pipeline using the published release plan

ℹ️ dep-graph-releaser does not come with a jenkins plugin which specifies the job. The reason for this is that the circumstances and the context is most likely very specific and differs in detail per use case. Hence we would need to provide a job which is so flexible and complex but most likely would still not be complete. Due to this reasons we provide a template which shall be adopted to ones needs.
<hr/>

It is up to you how you call `Main` with command `json`, see [[Commands|Commands]] for different possibilities. The following example uses the [[jenkins.pom|Commands#maven]]. Yet we do not have to extract it from the jar as explained on the [[Commands page|Commands#maven]] since we already did that during the set up of the [[Jenkins Server|Jenkins Server]].
See [Json command](https://github.com/loewenfels/dep-graph-releaser/blob/master/dep-graph-releaser-runner/src/main/kotlin/ch/loewenfels/depgraph/runner/commands/Json.kt) for detailed information regarding parameters.
<hr/>    
  
Following an excerpt of the pipeline script we are using (notice that we assume it is running on a linux machine).

```kotlin
//We use roughly the following parameters but do not keep them in the script because the list of artifactIdGroup id is a bit big
/*
properties([parameters([
    choice(name: 'artifactAndGroupId', choices: ['a list with projects we want to release see dgr-command releasable'], description: 'the content of the release.json file to publish'),
	booleanParam(name: 'skipCheckout', defaultValue: true, description: 'If checked we are not going to chekout projects (makes sense if you just want to see dependencies or if you have just checked out projects in the last build)'),
	string(name: 'disableReleaseFor', defaultValue: '.*disableReleaseCommandForMatchingProjects', description: 'Regex which specifies which projects should not be released (and are thus disabled)'),
        //not sure if the following works, on the GUI it is called Validating String Parameter
	validatingString(name: 'commitPrefix', defaultValue: '[DGR] DEV-', regularExpression: '\[DGR\] DEV-\d{5}', failedValidationMessage: 'Invalid commitPrefix', description: 'task which is the reason for the release') 
])])
*/

def repos = [
'list with all projects, their repo name respectively,',
'we want to analyse.'
]
def repoGroups = repos.collate(repos.size().intdiv(5))

def (tmpArtifactId, groupId) = params.artifactAndGroupId.split( 'groupId: ' )
def artifactId = tmpArtifactId.replaceAll(" -", "").trim()
currentBuild.displayName = currentBuild.displayName + " " + artifactId
def fileName = "release-${BUILD_NUMBER}.json"
if ("$groupId:$artifactId" ==~ params.disableReleaseFor) {
   error "You have to adjust the parameter disableReleaseFor ==> currently it would disable the root project as well which does not make sense." +
    "\nroot project: $groupId:$artifactId " +
    "\ndisableReleaseFor: ${params.disableReleaseFor}"
}

node('dgr') {
    def host = "https://${getJenkinsMaster()}"
    
    stage('checkout') {
       if (!params.skipCheckout) {
            echo "clean workspace, delete all content"
            sh "find * -maxdepth 0 -exec rm -r {} \\; 2> /dev/null || true"
            def consumers = (0..<repoGroups.size()).toList().collectEntries{["consumer $it" : consumer(repoGroups[it])]}
            parallel([failFast: true] + consumers)
        } else {
            echo "skipCheckout was checked, skipping checkout."
            currentBuild.displayName = currentBuild.displayName + " skipCheckout"
        }
    }
    
    stage('fetch pom-runner') {
        def jenkinsPom = 'jenkins.pom'
        sh "rm $jenkinsPom 2> /dev/null || true" // we ignore
        sh "wget $host/userContent/dep-graph-releaser/$jenkinsPom"
    }
    			
    stage('analyse') {
    	def mvnHome = tool 'maven-3.5'
        
        def jobMapping = /
                ch.loewenfels:loepa-pom=lib-loepa-parent
                com.jaxlion:jaxlion-login-modules=jaxlion-login-module
                ch.loewenfels.depgraph:dgr-1=apnoea-test-1
                ch.loewenfels.depgraph:dgr-2=apnoea-test-2
                ch.loewenfels.depgraph:dgr-3=apnoea-test-3
                ch.loewenfels.depgraph:dgr-4=apnoea-test-4
                ch.loewenfels.depgraph:dgr-5=apnoea-test-5
                /.stripIndent()

    	sh "'$mvnHome/bin/mvn' -f=jenkins.pom exec:java@json" +
    		" -DgId=$groupId" +
    		" -DaId=$artifactId" +
    		" -Ddir=./" +
    		" -Djson=./release-${BUILD_NUMBER}.json" +
    		" -DupdateDependencyJob=dgr-updater" +
    		" -DdryRunJob=dgr-dry-run" +
    		" -DremoteRegex=\"(?!ch\\.loewenfels:test).*#https://buildsystem.loewenfels.ch/jenkins\"" + //all jobs but the project with identifier ch.loewenfels:test are released on a remote jenkins instance
    		" -DrelativePathExcludeProjectsRegex=\"[^/]+/[^/]+/.+\"" +
    		" -DrelativePathToGitRepoRegex=\"^(.*)/\\\$\"" +
    		" -DrelativePathToGitRepoReplacement=\"ssh://repoDomain/\\\$1\"" +
    		" -DregexParams=\".*#branch.name=master" + //param `branch.name` is passed to all projects
                            "\ncom.example:.*#release=true" + //param `release` is only passed for projects with groupId com.example
                        "\"" + 
    		" -DdisableRegex=\"${params.disableReleaseFor}\"" + 
    		" -DjobMapping=\"$jobMapping\"" +
            " -buildWithParamJobs=\"com.example:.*#maven#releaseVersion;nextDevVersion;additionalParams"+
                "\ncom.example.test:.*#query#relVersion;devVersion" + //multiple regex are separated by \\n (which will be shown as newline on the GUI)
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
}

def consumer(List<String> repos) {
    return {
       repos.each {
           checkoutRepo(it)
       }
    }
}

def checkoutRepo(repo) {
    checkout(
        changelog: false, 
        poll: false, 
        scm: [$class: 'GitSCM', 
            branches: [[name: 'refs/heads/master']], 
            browser: [$class: 'GitBlitRepositoryBrowser', projectName: repo, repoUrl: 'https://yourRepo'],
            doGenerateSubmoduleConfigurations: false, 
            extensions: [
                [$class: 'CloneOption', depth: 0, honorRefspec: true, noTags: true, reference: '', shallow: true], 
                [$class: 'RelativeTargetDirectory', relativeTargetDir: repo]
            ], 
            submoduleCfg: [], 
            userRemoteConfigs: [
                [credentialsId: 'xxx-yyy', name: 'origin', refspec: '+refs/heads/master:refs/remotes/origin/master', url: "ssh://gitUseryourRepo/$repo"]
            ]
        ]
    )
}

String getJenkinsMaster() {
    return env.BUILD_URL.split('/')[2]
}

String getPipelineUrl(String host, String fileName) {
    return "$host/userContent/dep-graph-releaser/index.html#../../job/${JOB_NAME}/${BUILD_NUMBER}/artifact/$fileName&publishJob=job/dgr-publisher"
}
```    