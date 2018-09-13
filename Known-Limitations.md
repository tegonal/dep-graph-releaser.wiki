Dependent Graph Releaser does currently not support (pull requests are more than welcome):
- version managed in a property which itself refers to a property: `<properties><a>${b}</a><b>1.0.0</b></properties>`.
- version which is partly static and partly a property: `<version>1.0.0-${BUILD_NUMBER}</version>`.
- version managed in a property which is defined elsewhere and there it is not used in a dependency  
   ℹ️ as workaround you can define a dependency in dependencyManagement which uses the property. Same trick can be used to update a property which is used elsewhere than in a dependency (e.g. in a plugin dependency)
- groupId or artifactId which are built up by properties: `<artifactId>myLib${myLib.major}</artifactId>`
- dependencies only defined in profiles (not yet tested, might be that it already works).
- simple regex replacement is used to update dependencies: if you have files containing malformed xml in comments, then updating dependencies might be erroneous.
- disabling a submodule does not work with the `-disableRegex` option, you have to disable the multi-module instead.
- tested primarily in Chrome, partially in Firefox and both only on Windows (IE most probably does not work).
- does not work for plugin dependencies (see workaround above)
- recovery from ongoing processes is implemented except the edge case that: if a job is triggered and you navigate away (or the browser crashes) before we had the chance to save the new state (queueing) then we will not recover properly. Yet, most likely a re-trigger of the job will fail and a user can mark manually that the job was already successful beforehand. Thus we recognise the limitation but do not see it as bothering
- multibranch pipelines are not (yet) supported (please open a feature request if you need it) and the [[Update Job|Update Job]] pushes back to master.
- login to jenkins currently works via cookie and therefore you need to allow jenkins instances to set cookies. 
- The login does not work with the new api tokens from Jenkins 2.129 and upwards (please :+1: for [#57](https://github.com/loewenfels/dep-graph-releaser/issues/57) if you need it)