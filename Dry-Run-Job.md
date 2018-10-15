*Purpose*: Perform a dry-run of a release

*How*: 
1. provide the project to release (e.g. checkout) unless `params.skipCheckout` is true
2. depending on passed argument for parameter `command`
    1. update a dependency for the project calling `Main` with the command `update` (or use another mechanism to update the dependency)
    2. release the project calling `mvn install` on the project
3. create a link to the corresponding pipeline using the published release plan

*Details*

The idea is to simulate a release by installing the root artifact into a local repository (see `m2` below). Depending projects are then updated with the new temporary release-version and released as well. 

*Restrictions*

In order that this works, we need to make sure that the dry-run job runs always on the same node -- otherwise we install in different local repositories and will not find a previously released artifact.
<hr/>

It is up to you how you call `Main` with command `update`, see [[Commands|Commands]] for different possibilities. The following example uses the [[jenkins.pom|Commands#maven]]. Yet we do not have to extract it from the jar as explained on the [[Commands page|Commands#maven]] since we already did that during the set up of the [[Jenkins Server|Jenkins Server]].
<hr/>

ℹ️ dep-graph-releaser does not come with a jenkins plugin which specifies the job. The reason for this is that the circumstances and the context is most likely very specific and differs in detail per use case. Hence we would need to provide a job which is so flexible and complex but most likely would still not be complete. Due to this reasons we provide a template which shall be adopted to ones needs instead.
<hr/>

Following an excerpt of our jenkins pipeline script (notice that we assume it is running on a linux machine)

```kotlin
properties([parameters([
	choice(name: 'command', choices: ['update', 'release'], description: 'we either perform a release or update a dependency'),
	string(name: 'pathToProject', description: 'The path to the project, e.g. nil/elm-transformer<br/>'),
	booleanParam(name: 'skipCheckout', defaultValue: true, description: 'Skips checkout of the project if checked. Otherwise it makes a checkout and a hard-reset afterwards'),
	string(name: 'releaseId', description: 'Identifies the dry-run process as a whole'),
        string(name: 'releaseVersion', description: 'The release version of this artifact - only used for the command release'),
	string(name: 'groupId', description: 'The maven groupId of the dependency - only used for the command update'),
	string(name: 'artifactId', description: 'The maven artifactId of the dependency - only used for the command update'),
	string(name: 'newVersion', description: 'The new version of the dependency - only used for the command update'),
])])


def addition = params.command == "update" ? ", ${params.artifactId}" : "${params.releaseVersion}"
currentBuild.displayName = "${BUILD_NUMBER} ${params.command} ${params.pathToProject} $addition"

node('aSingleNodeShouldAllRunOnTheSameNode') {
    def workspace = "${WORKSPACE.substring(0, WORKSPACE.lastIndexOf('/'))}/$JOB_NAME-workspace"
    def m2 = "$workspace/.m2"

    stage('initialise workspace') {
        mkDirIfNotExist(workspace)
        mkDirIfNotExist(m2)
    }
    
    dir("$workspace/${params.releaseId}") {
        def repo = determineRepo(params.pathToProject)
        def repoExists = fileExists("./$repo")
            
        stage('checkout') {
            if (params.skipCheckout) {
                def repoPath = "$workspace/${params.releaseId}/$repo"
                if (!fileExists(repoPath)) {
                    error "skipCheckout was checked but repo does not exist: $repoPath"
                }
                echo "skipping checkout because skipCheckout was checked"
            } else {
                sh "rm -r ./$repo 2> /dev/null || true"
                checkoutRepo(repo)
                sh "git -C \"./${params.pathToProject}\" reset --hard origin/master"
            }
        }
        
        stage('fetch pom-runner') {
            def jenkinsPom = 'jenkins.pom'
            //remove if if you want to retrieve a newer version of dep-graph-releaser for an existing release process
            if (!fileExists("./$jenkinsPom")) {
                def host = "http://${getJenkinsMaster()}"
                sh "wget $host/userContent/dep-graph-releaser/$jenkinsPom"
            } else {
                echo "$jenkinsPom already exists, most probably already retrieved earlier."   
            }
        }
        
        dir("./${params.pathToProject}") {
            def mvnHome = tool 'maven-3.5'
            
            stage('releasable') {
                //TODO can be simplified once 3.0.0-M3 is released
                //see https://github.com/apache/maven-enforcer/pull/36
                def profile = """
                <profile>
                    <id>dgr-dry-run</id>
                    <build>
                        <plugins>
                            <plugin>
                                <groupId>org.apache.maven.plugins</groupId>
                                <artifactId>maven-enforcer-plugin</artifactId>
                                <version>3.0.0-M2</version>
                                <executions>
                                  <execution>
                                    <id>default-cli</id>
                                    <goals>
                                      <goal>enforce</goal>
                                    </goals>
                                    <configuration>
                                      <rules>
                                        <requireReleaseDeps>
                                          <message>No Snapshots Allowed!</message>
                                        </requireReleaseDeps>
                                      </rules>
                                      <fail>true</fail>
                                    </configuration>
                                  </execution>
                                </executions>
                            </plugin>
                        </plugins>
                    </build>
                </profile>
                """.stripIndent().replace("\n", "\\n")
                sh "cp ./pom.xml ./pom-dry-run.xml"
                sh """if grep -q '</profiles>' ./pom-dry-run.xml ; then 
                    sed -i 's#</profiles>#${profile}</profiles>#g' ./pom-dry-run.xml
                else
                    sed -i 's#</project>#<profiles>${profile}</profiles></project>#g' ./pom-dry-run.xml
                fi
                """
                
                sh "'$mvnHome/bin/mvn' -Pdgr-dry-run enforcer:enforce" +
                    " -f=./pom-dry-run.xml" +
                    " -Dmaven.repo.local=$m2"
            }

            stage('update') {
                doIfCommandIs("update") {
                    sh "ls -la $m2/../"
                    sh "'$mvnHome/bin/mvn' -f=$workspace/${params.releaseId}/jenkins.pom exec:java@update" + 
                    " -Dpom=./pom.xml" +
                    " -DgId=${params.groupId}" +
                    " -DaId=${params.artifactId}" +
                    " -DnewVersion=${params.newVersion}" +
                    " -Dmaven.repo.local=$m2"
                    
                    env.JAVA_HOME="${tool 'jdk8'}"
                    env.PATH="${env.JAVA_HOME}/bin:${env.PATH}"
                    sh "'$mvnHome/bin/mvn' clean test-compile " +
                        " -Dmaven.repo.local=$m2"
                }
            }
            
            stage('release') {
                doIfCommandIs("release") {
                    env.JAVA_HOME="${tool 'jdk8'}"
                    env.PATH="${env.JAVA_HOME}/bin:${env.PATH}"
                    sh "'$mvnHome/bin/mvn' versions:set -DnewVersion=${params.releaseVersion} -Dmaven.repo.local=$m2"
                    sh "'$mvnHome/bin/mvn' clean install" +
                        " -Dmaven.repo.local=$m2"
                }
            }
        }
    }
    
    stage('cleanup') {
        dir(workspace) {
            //remove folders which are older than 5 days
            sh "find * -maxdepth 0 -mtime +5 -exec rm -r {} \\; || true"
            sh "find .m2/ch/loewenfels* -maxdepth 5 -type d -mtime +5 -exec rm -r {} \\; || true"
            sh "find .m2/com/jaxlion* -maxdepth 5 -type d -mtime +5 -exec rm -r {} \\; || true"
        }
    }
}

def doIfCommandIs(String command, Closure action) {
    if(params.command == command) {
        action()
    } else {
        echo "skipping $command, command != $command but ${params.command}"  
    }
}

def getJenkinsMaster() {
    return env.BUILD_URL.split('/')[2].split(':')[0]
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

def mkDirIfNotExist(String dir) {
    if (!fileExists(dir)) {
        sh "mkdir $dir"
    } else {
        echo "dir $dir already exists"
    }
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

## Troubleshooting
In case a dependency cannot be found, it might be necessary to force an update, this can be achieved with the `-U` option for maven