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

6. Install Plugins
The jobs shown here in this wiki make use of at least the following plugins:
- [Badge](https://plugins.jenkins.io/badge)
- [Pipline Declarative](https://plugins.jenkins.io/pipeline-model-definition)
- [Extended Choice Parameter Plugin](https://plugins.jenkins.io/extended-choice-parameter)

You don't have to use those but then obviously you have to adapt the jobs.

7. Anonymous Read Access
The jobs always fetch the jenkins.pom we deployed in step 2. above to call Main with a corresponding command. In case you have not set up anonymous read access, then `curl` call will fail with 403. Either you enable anonymous read access or you have to provide authentication to `curl` (e.g. by using an auth token)

8. Set up maven repository
Next to install maven as tool (we used `maven-3.5` as tool name, in case you use another name, then adopt job templates), you need to set up remote repositories so that dependent-graph-releaser can be downloaded:
```
<?xml version="1.0" encoding="UTF-8" ?>
<settings xsi:schemaLocation='http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd'
          xmlns='http://maven.apache.org/SETTINGS/1.0.0' xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'>
    
    <profiles>
        <profile>
            <id>bintray</id>
            <repositories>
                <repository>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                    <id>central</id>
                    <name>bintray</name>
                    <url>https://jcenter.bintray.com</url>
                </repository>
                <repository>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                    <id>bintray-robstoll-copies</id>
                    <name>bintray</name>
                    <url>https://dl.bintray.com/robstoll/copies</url>
                </repository>
            </repositories>
        </profile>
    </profiles>
    <activeProfiles>
        <activeProfile>bintray</activeProfile>
    </activeProfiles>
</settings>
```

8. Create different Jenkins Jobs
    We need several jobs to integrate dep-graph-releaser with Jenkins. They are described on separate pages:
    - [[Analyse Job|Analyse Job]]
    - [[Publish Job|Publish Job]]
    - [[Update Job|Update Job]]
    - [[Dry Run Job|Dry Run Job]]

# Troubleshooting

## Script Approval 
job's call methods which are normally not allowed in a sandbox environment which means, if you keep it in the sandbox (recommended) then you need to approve some calls (Jenkins -> Manage Jenkins -> In Process Script Approval
