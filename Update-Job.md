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

String determineRepo(String pathToProject) {
    def firstSlash = pathToProject.indexOf('/')
    def prefix = pathToProject.substring(0, firstSlash)
    def name = pathToProject.size() > firstSlash + 1 
        ? pathToProject.substring(firstSlash + 1, pathToProject.indexOf('/', firstSlash + 1))
        : ""
    return "$prefix/$name"
}
```
 