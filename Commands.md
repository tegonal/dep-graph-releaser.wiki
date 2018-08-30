# Set Up
dep-graph-releaser provides currently three ways of executing commands.
1. clone the repo and use gradle tasks: `gr ...`
2. download a distribution zip and run `Main` from your console (using a .bat or .sh file)
3. copy the jenkins.pom and use maven: `mvn exec:java@...`

The following subsections show the necessary steps for each method.

## gradle
1. git clone https://github.com/loewenfels/dep-graph-releaser.git
2. `gr man` => this will show you all available commands and their expected arguments as if you would run the commands via console. You have to pass your arguments to `gr` with `-Parg=...` where optional arguments such as `-command` are supplied without preeceeding `-`. For instance, you can use `gr man -Pcommand=json`

## console
1. Download a distribution zip (contains dep-graph-releaser and all libraries) from [bintray](https://dl.bintray.com/loewenfels/oss/ch/loewenfels/dep-graph-releaser-runner/)
   1. chose a desired version
   2. click on `dep-graph-releaser-runner-x.y.z.zip` (where x.y.z stands for your desired version)
2. extract the zip
3. open command prompt and change to the location where you extracted the zip
4. make sure the `dgr.bat` or `dgr.sh` have the necessary execution rights (e.g, `chmod +x ./dgr.sh`)
5. run `./dgr man` (might be that you have to provide the file extension as well, e.g. `./dgr.sh man`) => this will show you all available commands and their expected arguments
   - e.g. use `./dgr man -command=json` to see details about the `json` command

## maven
1. Download the jenkins.pom from [bintray](https://dl.bintray.com/loewenfels/oss/ch/loewenfels/dep-graph-releaser-runner/)
   1. chose a desired version
   2. click on `dep-graph-releaser-runner-x.y.z-resources.jar` (where x.y.z stands for your desired version)
2. Open the jar with an archive tool (your prefered zip tool) and extract `jenkins.pom` -> alternatively you can extract the jar and then delete the other files :wink:
3. have a look into the jenkins.pom to see the available commands and what arguments they expect. In contrast to using [gradle](#gradle) or run dep-graph-releaser directly from [console](#console) you have to provide optional parameters as well

# List of commands
As described in the [Set Up](#set-up) section you can use the `man` command to get a list of available commands, the documentation is there and is not repeated here on purpose - alternatively you can look into the source code directly. Following the links of the commands:
- [dependents](https://github.com/loewenfels/dep-graph-releaser/blob/master/dep-graph-releaser-runner/src/main/kotlin/ch/loewenfels/depgraph/runner/commands/DependentProjects.kt)
- [html](https://github.com/loewenfels/dep-graph-releaser/blob/master/dep-graph-releaser-runner/src/main/kotlin/ch/loewenfels/depgraph/runner/commands/Html.kt)
- [json](https://github.com/loewenfels/dep-graph-releaser/blob/master/dep-graph-releaser-runner/src/main/kotlin/ch/loewenfels/depgraph/runner/commands/Json.kt)
- [releasable](https://github.com/loewenfels/dep-graph-releaser/blob/master/dep-graph-releaser-runner/src/main/kotlin/ch/loewenfels/depgraph/runner/commands/PrintReleasableProjects.kt)
- [update](https://github.com/loewenfels/dep-graph-releaser/blob/master/dep-graph-releaser-runner/src/main/kotlin/ch/loewenfels/depgraph/runner/commands/UpdateDependency.kt)

and of course the [man](https://github.com/loewenfels/dep-graph-releaser/blob/master/dep-graph-releaser-runner/src/main/kotlin/ch/loewenfels/depgraph/runner/commands/Man.kt) command as such.