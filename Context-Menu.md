Dep-graph-releaser provides further functionality which lets you interact with the process or delivers further information.
The following sections are split up into context menu per project and context menu per command. As a side notice, the context menu is usually the one which appears when you do a right click (for right-hander) on something.

# Project
![Project Context Menu](https://loewenfels.github.io/dep-graph-releaser/project-context-menu.png "context menu of project dgr-4")

Currently there is just one functionality. When you do a right click on a project you will have the possibility to get a git clone command for the corresponding project.

# Command
The context menu for commands appear when you open the context menu for either the toggle of the command or the square with the icon indicating the current state of the command. Following an example when no process is running or in other words when we open the context menu via toggle:

![Command Context Menu](https://loewenfels.github.io/dep-graph-releaser/command-context-menu.png "context menu of the command JenkinsUpdateDependency")

## Set Command as Succeeded
This functionality is very powerful and gives you the steering wheel of the process back into your hands. That might sound good to you but you are certainly eager to know how you can use it. Following a few scenarios.

### Failed Command Succeeded
There might be cases where a command fails (or at least it seems so) even though everything worked fine. There are unfortunately many reasons for this and we are going to mention only a few:
- A Jenkins job failed due to an out-of-memory problem at the end of the job. Yet, every step was carried out and only the success state could not be pushed back
- Jenkins required longer than usual to queue a triggered job, dep-graph-releaser fails because it believes Jenkins is unavailable but the trigger worked eventually and the job ended with success
- A Jenkins job required much longer than anticipated and we run into a timeout believing that we deal with a zombie job, the job eventually ends successfully
- you can surely come up with another reason

In all those cases it would be ugly if we had to re-trigger the job again. It might even be impossible or catastrophic to do so (e.g. we already shipped a release in a continuous delivery scenario). But relax... in such cases you can just set the command to Succeeded and carry on with the process (click on re-trigger in the [[Menu Bar|Menu Bar]] afterwards) as if the command succeeded from the very beginning. 

### Only Update a Version
Say you did a release manually (for whatever reason, we suggest to use dep-graph-releaser though :wink:) but do not want to update and release all the dependent projects manually as well. You can use dep-graph-releaser to do this job for you:
1. Create the pipeline for the corresponding project
2. Make sure the version of the root project is correct
3. Set its release command to succeeded.
4. Save your changes (click on Save in the [[Menu Bar|Menu Bar]])
5. Start your release
Since the root project's release command is already succeeded, it will be skipped and the process continues with the rest of the projects and commands.

### Other Scenarios
You have another scenario where this functionality was useful? Feel free to open an issue and tell us about it. It is always good to know how users use dep-graph-releaser.

## Set Command as Deactivated
The purpose of this functionality is to deactivate a failed command. 

Let's say you have started a release and some project fails due to some breaking changes (you could use the dry-run to detect such cases but let us neglect that for a moment). Because you know that the fix will take quite a bit of time you can deactivate the failed command. Accordingly update commands of dependent projects will be deactivated as well as their release command. Now you can carry on with the process (click on re-trigger in the [[Menu Bar|Menu Bar]]).

## Re-Trigger Command immediately
This functionality lets you re-trigger a command before the whole process as such has ended. 

Let's say you have a bigger pipeline, e.g. 50 - 100 projects. You might be tempted to have a look a the pipeline from time to time to see its current state (we might [introduce push notifications](https://github.com/loewenfels/dep-graph-releaser/issues/58), :+1: the issue if you like the idea). Say the Jenkins job behind the command failed because of a misconfiguration in the Jenkins job. You are able to fix the misconfiguration quickly. In such a situation it would be a pity if you had to wait until the whole process has ended. But you don't, you can use this functionality to re-trigger the failed command immediately.

## Set Command to Succeeded and Continue
This functionality connects [Set Command to Succeeded](#set-command-to-succeeded) with [Re-Trigger Command immediately](#re-trigger-command-immediately). It lets you set a failed command to succeeded and immediately continues with dependent commands. 

So the scenario for its usage is similar to the one described in [Re-Trigger Command immediately](#re-trigger-command-immediately). Say you have a big pipeline, one command fails due to an out-of-memory at the end of a jenkins job (meaning all steps were carried out successfully). In such a situation you can use this functionality.

## Re-Poll Command
This functionality is useful if a command fails due to a timeout. As usual you can click on the command to navigate to the console of the corresponding jenkins job. In case you see that the job is still running correctly (is not a zombie or such), then it makes sense to re-poll the command. This means now new job is triggered but we give the existing job more time to complete.