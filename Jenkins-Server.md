# Set Up
The following guide shows how you can integrate dep-graph-releaser with your Jenkins instance.

1. Get the latest resources at [bintray](https://dl.bintray.com/loewenfels/oss/ch/loewenfels/dep-graph-releaser-runner/)
   1. click on the latest version (or chose the one you want to use)
   2. download the ...-resources.jar
   3. extract it and delete the folder META-INF
2. Connect to your jenkins master (e.g., via ssh)
   1. change to the directory JENKINS_HOME/userContent (typically `cd /home/jenkins/userContent`)
   2. `mkdir dep-graph-releaser`
3. Copy the extracted resources to JENKINS_HOME/userContent/dep-graph-releaser
   1. Visit http(s)://JENKINS_URL/userContent/dep-graph-releaser/pipeline.html
   2. Most probably you will only see `Loading...` and nothing happens. That is due to
      [security measurements](https://wiki.jenkins.io/display/JENKINS/Configuring+Content+Security+Policy), see next step
4. If Loading failed in the previous step (which is the default behaviour) 
   then you need to modify the following system property: `hudson.model.DirectoryBrowserSupport.CSP`
   1. Open up the Jenkins Script Console and run: 
      ```groovy
      System.setProperty("hudson.model.DirectoryBrowserSupport.CSP", "sandbox allow-same-origin allow-scripts; script-src 'self'");
      ```
      This will allow that scripts of the same domain (same protocol and port) can be executed.
   2. The `Loading...` should now disappear (force reload if it does not, could also be caching)
   3. In order that this change survives a restart of jenkins, you have to modify the JENKINS_JAVA_OPTIONS in the Jenkins config (typically at `/etc/sysconfig/jenkins`) and add the above mentioned system property.
      For instance, you could modify it as follows:
      ```
      # Original before modification for dep-graph-releaser
      # JENKINS_JAVA_OPTIONS="-Djava.awt.headless=true -server -Xmx2g"
      #
      # Modified version to allow dep-graph-releaser to execute its javascripts
      JENKINS_JAVA_OPTIONS="-Djava.awt.headless=true -server -Xmx2g -Dhudson.model.DirectoryBrowserSupport.CSP=\"sandbox allow-same-origin allow-scripts; script-src 'self'\""
      ```
5. Set up CORS, we use the [Cors Filter Plugin](https://wiki.jenkins.io/display/JENKINS/Cors+Filter+Plugin) but you can do it differently. The important part is, that Jenkins allows:
   - the custom header: `Jenkins-Crumb` so that we can [issue crumbs](https://wiki.jenkins.io/display/JENKINS/Remote+access+API#RemoteaccessAPI-RemoteAPIandsecurity).
   - exposes `Location` header so that we get the queued item id when we trigger a build.       
   In case you are using the cors filter plugin, then it looks as follows (where you need to replace jenkinsUrl with your URL):  
   ![cors filter plugin settings](https://loewenfels.github.io/dep-graph-releaser/cors_filter_plugin_settings.png)
   Following the values so that you can copy & paste them:
     - Access-Control-Allow-Methods: GET, HEAD, OPTIONS, POST, PUT
     - Access-Control-Allow-Headers: Jenkins-Crumb, Origin, Accept, X-Requested-With, Content-Type, Access-Control-Request-Method, Access-Control-Request-Headers, Authorization
     - Access-Control-Expose-Headers: Location
     - Access-Control-Max-Age: 999

6. Create a job which runs Main with command `json`

    You can either use the `jenkins.pom` to trigger Main (with the advantage that maven deals with dependency resolution/caching etc.) or you can the distribution [zip](https://dl.bintray.com/loewenfels/oss/ch/loewenfels/dep-graph-releaser-runner/) (chose version and then *.zip) which contains all necessary libraries as well as a `.bat` and an `.sh` file.
      
    Following an excerpt of the pipeline script we are using: 
    ```kotlin
    if ("$groupId:$artifactId" ==~ params.disableReleaseFor) {
       error "You have to adjust the parameter disableReleaseFor ==> currently it would disable the root project as well which does not make sense." +
        "\nroot project: $groupId:$artifactId " +
        "\ndisableReleaseFor: ${params.disableReleaseFor}"
    }
    
    def host = "https://${getJenkinsMaster()}"
    
    stage('fetch pom-runner') {
        def jenkinsPom = 'jenkins.pom'
        sh "rm $jenkinsPom 2> /dev/null || true"
        sh "wget $host/userContent/dep-graph-releaser/$jenkinsPom"
    }
    			
    stage('analyse') {
    	def mvnHome = tool 'maven-3.5'
    	sh "'$mvnHome/bin/mvn' -f=jenkins.pom exec:java@json" +
    		" -DgId=${groupId.trim()}" +
    		" -DaId=${artifactId}" +
    		" -Ddir=./" +
    		" -Djson=./release-${BUILD_NUMBER}.json" +
    		" -DupdateDependencyJob=dgr-updater" +
    		" -DdryRunJob=dgr-dry-run" +
    		" -DremoteRegex=\".*#https://buildsystem.loewenfels.ch/jenkins\"" +
    		" -DrelativePathExcludeProjectsRegex=\"[^/]+/[^/]+/.+\"" +
    		" -DrelativePathToGitRepoRegex=\"^(.*)/\\\$\"" +
    		" -DrelativePathToGitRepoReplacement=\"ssh://gerrit.loewenfels.ch:29418/\\\$1\"" +
    		" -DregexParams=\".*#branch.name=master\"" +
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
7. Set up a job which runs Main with command `update`

    Following an excerpt of our jenkins pipeline script
    ```kotlin
    node('dgr') {
		def host = "https://${getJenkinsMaster()}"
		
		dir(params.releaseId) {
			stage('checkout') {
				def repo = determineRepo(params.pathToProject)
				checkoutRepo(repo)
			}
			
			stage('fetch pom-runner') {
				def jenkinsPom = 'jenkins.pom'
				sh "rm $jenkinsPom 2> /dev/null || true"
				sh "wget $host/userContent/dep-graph-releaser/$jenkinsPom --no-check-certificate"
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
					sh "'$mvnHome/bin/mvn' clean test-compile " +
						" -Dmaven.javadoc.skip=true" +
						" -Djavax.xml.accessExternalSchema=all"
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


8. Set up a job which publishes modified release.json

    Following an excerpt of our jenkins pipeline script
    ```kotlin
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
    
9. Set up a job which performs the dry run

    Following an excerpt of our jenkins pipeline script
    ```
    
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
    		
    		stage('update') {
    			doIfCommandIs("update") {
    				sh "ls -la $m2/../"
    				sh "'$mvnHome/bin/mvn' -f=$workspace/${params.releaseId}/jenkins.pom exec:java@update" + 
    				" -Dpom=./pom.xml" +
    				" -DgId=${params.groupId}" +
    				" -DaId=${params.artifactId}" +
    				" -DnewVersion=${params.newVersion}" +
    				" -Dmaven.repo.local=$m2"
    			}
    		}
    		
    		stage('release') {
    			doIfCommandIs("release") {
    				env.JAVA_HOME="${tool 'jdk8'}"
    				env.PATH="${env.JAVA_HOME}/bin:${env.PATH}"
    				sh "ls -la $m2/../"
    				sh "'$mvnHome/bin/mvn' versions:set -DnewVersion=${params.releaseVersion} -Dmaven.repo.local=$m2"
    				sh "ls -la $m2/../"
    				sh "'$mvnHome/bin/mvn' clean install" +
    					" -Dmaven.repo.local=$m2" +
    					" -Dmaven.javadoc.skip=true" +
    					" -Djavax.xml.accessExternalSchema=all"
    			}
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