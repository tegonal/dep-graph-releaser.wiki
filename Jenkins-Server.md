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
   
6. Create a job which runs MainKt with command `json`
    - an example will follow using maven. 
      In short, you can use the [jenkins.pom](https://github.com/loewenfels/dep-graph-releaser/tree/master/dep-graph-releaser-runner/src/jenkins.pom)
      if you use mvn (to retrieve dependencies).
    - if you want to run MainKt directly then you can use the [zip](https://dl.bintray.com/loewenfels/oss/ch/loewenfels/dep-graph-releaser-runner/) (chose version and then *.zip)
      containing all necessary libraries as well as a `.bat`
7. Set up a job which publishes modified release.json
8. Set up a job which runs MainKt with command `remote`