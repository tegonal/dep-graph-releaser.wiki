*Purpose*: Update a dependency with a new version

*How*: 
1. provide the project to update (e.g. checkout)
2. call `Main` with command `update` (or use another mechanism to update the dependency)
3. test if the update was successful
4. persist the change (e.g. commit)
<hr/>

ℹ️ dep-graph-releaser does not come with a jenkins plugin which specifies the job. The reason for this is that the circumstances and the context is most likely very specific and differs in detail per use case. Hence we would need to provide a job which is so flexible and complex but most likely would still not be complete. Due to this reasons we provide a template which shall be adopted to ones needs instead.
<hr/>

Following an excerpt of our jenkins pipeline script (notice that we assume it is running on a linux machine)
```kotlin
properties([parameters([
	string(name: 'pathToProject', description: 'The path to the project, e.g. nil/elm-transformer<br/>'),
	string(name: 'groupId', description: 'The maven groupId of the dependency - only used for the command update'),
	string(name: 'artifactId', description: 'The maven artifactId of the dependency - only used for the command update'),
	string(name: 'newVersion', description: 'The new version of the dependency - only used for the command update'),
	string(name: 'commitPrefix', defaultValue: '[DGR]', description: 'Prefix for the resulting git commit, you might want to prefix it with a <code>DEV-..</code> => <code>DEV-12345 [DGR]</code>'),
	string(name: 'releaseId', description: 'Creates a folder based on this releaseId and checks out all projects to this folder. Use the same id for the same release process (will spare some disc space, we don\'t checkout the same project multiple times on the same node).'),
])])

currentBuild.displayName = "${BUILD_NUMBER} ${params.pathToProject}, ${params.artifactId}:${params.newVersion}"

node('dgr') {
    def host = "https://${getJenkinsMaster()}"
    
    dir(params.releaseId) {
        stage('checkout') {
            def repo = determineRepo(params.pathToProject)
            //TODO checkoutRepo(repo)
        }
        
        stage('fetch pom-runner') {
            def jenkinsPom = 'jenkins.pom'
            sh "rm $jenkinsPom 2> /dev/null || true"
            sh "wget $host/userContent/dep-graph-releaser/$jenkinsPom"
        }
        
        dir("./${params.pathToProject}") {
       
            stage('update') {
                //in case we have previously committed something and were not able to push
                sh "git reset --hard origin/master"
                def mvnHome = tool 'maven-3.5'
                sh "'$mvnHome/bin/mvn' -f=${WORKSPACE}/${params.releaseId}/jenkins.pom exec:java@update" + 
                    " -Dpom=./pom.xml" +
                    " -DgId=${params.groupId}" +
                    " -DaId=${params.artifactId}" +
                    " -DnewVersion=${params.newVersion}"
            }
            
            stage('test-compile') {
                def mvnHome = tool 'maven-3.5'
                env.JAVA_HOME="${tool 'jdk8'}"
                env.PATH="${env.JAVA_HOME}/bin:${env.PATH}"
                sh "'$mvnHome/bin/mvn' clean test-compile" // you could also call `mvn clean verify` here
            }
            
            stage('commit') {
                withCredentials([sshUserPrivateKey(credentialsId: 'xxx', keyFileVariable: 'GIT_SSH_KEY')]) {
                    try {
                        sh 'echo ssh -i $GIT_SSH_KEY -l git \\"\\$@\\" > use_ssh.sh'
                        sh 'chmod +x use_ssh.sh'
                        withEnv(["GIT_SSH=${WORKSPACE}/${params.releaseId}/${params.pathToProject}use_ssh.sh", 'GIT_SSH_VARIANT=ssh']) {
                            sh 'git config user.email "buildsystem@loewenfels.ch"'
                            sh 'git config user.name "buildsystem"'
                            sh 'git add pom.xml'
                            sh "git commit -m \"${params.commitPrefix} update ${params.groupId}:${params.artifactId} to ${params.newVersion}\""
                            // one way to deal with regular pushes which hinder us from pushing
                            //sh 'git fetch origin master' // get latest changes (in case someone pushed since we checked out)
                            //sh 'git rebase origin/master' // might be that the code does no longer compile. We don't check that again, it compiled before and we blame the one who pushed in the meantime :P
                            sh "git push origin HEAD:master"
                        }
                    } finally {
                        sh 'rm use_ssh.sh'
                    }
                }
            }
        }
    }
}

String getJenkinsMaster() {
    return env.BUILD_URL.split('/')[2]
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
                [credentialsId: 'xxx-yyy', name: 'origin', refspec: '+refs/heads/master:refs/remotes/origin/master', url: "ssh://gitUser@yourRepo/$repo"]
            ]
        ]
    )
}

String determineRepo(String pathToProject) {
    def firstSlash = pathToProject.indexOf('/')
    def prefix = pathToProject.substring(0, firstSlash)
    def name = pathToProject.size() > firstSlash + 1 
        ? pathToProject.substring(firstSlash + 1, pathToProject.indexOf('/', firstSlash + 1))
        : ""
    return "$prefix/$name"
}
```
 