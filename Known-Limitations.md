The Dependent Graph Releaser has its limitations. Some of them are on our road map but have low priority and there are others which we do not intend to resolve/remove at all. 

All of the limitations have in common that they do not bother us. And since we only intend to implement features which are used by someone, we keep the limitations. Thus, in case they limit you, then please let us know it by [opening an issue](https://github.com/loewenfels/dep-graph-releaser/issues/new). 

# Limitations on our roadmap
All of them have low priority though:
- version managed in a property which itself refers to a property: `<properties><a>${b}</a><b>1.0.0</b></properties>`.
- version which is partly static and partly a property: `<version>1.0.0-${BUILD_NUMBER}</version>`.
- version which consists more than one property: `<version>$version$versionSuffix</version>`
- version managed in a property which is defined elsewhere and there it is not used in a dependency  
  ℹ️ see [workaround to update properties](#workaround) as a way to solve this issue
- groupId or artifactId which are built up by properties: `<artifactId>myLib${myLib.major}</artifactId>`
- dependencies only defined in profiles (not yet tested, might be that it already works).
- simple regex replacement is used to update dependencies: if you have files containing malformed xml in comments, then updating dependencies might be erroneous.
- does not analyse plugin dependencies (see [workaround to update properties](#workaround))
- multibranch pipelines are not (yet) supported (please open a feature request if you need it) and the [[Update Job|Update Job]] pushes back to master.
- login to Jenkins currently works via cookie and therefore you need to allow Jenkins instances to set cookies. In case you block all third-party cookies in your browser (which we recommend) then, depending on the used browser, you might need to define exceptions.
- tested primarily in Chrome, partially in Firefox and both only on Windows (IE currently does not work, we use [window.fetch](https://caniuse.com/#search=fetch)).

# Limitations not on our roadmap
- disabling a submodule does not work with the `-disableRegex` option, you have to disable the multi-module instead.
- recovery from ongoing processes is implemented except the edge case that: if a job is triggered and you navigate away (or the browser crashes) before we had the chance to save the new state (queueing) then we will not recover properly. Yet, most likely a re-trigger of the job will fail and a user can mark manually that the job was already successful beforehand. Thus we recognise the limitation but do not see it as bothering.

# Workaround to update properties
You can use a property in combination with an entry in `<dependencyManagement>` to update a property. The dependencyManagement entry does not have to be used in `<dependencies>`. It is merely defined so that the Dependent Graph Releaser acknowledge it as dependency. 

Now that you have a property set up which is managed by the Dependent Graph Releaser you can use it to manage dependency-unrelated features. For instance, you can use it to update a plugin dependency. And of course in all other places where properties come in handy.
