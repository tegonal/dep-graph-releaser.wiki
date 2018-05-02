Following a short description for each button 

# Save
Saves the modified release.json via a Jenkins job which published the modified version (see [[Jenkins Server|Jenkins Server]])

# Download
Downloads the current version of the release.json.

# Dry Run
The button _Dry Run_ triggers all commands but in a dry run way, meaning no releases are triggered, no git tags set etc.

# Start Release
The button _Start Release_ triggers the root project (the left outer most one) and is working his way through the pipeline.

# Explore Release Order
The button _Explore Release order_ is mainly here to simulate akward situations but you can use it to see how the pipeline is potentially worked off without triggering any jobs.

You can make a job fail on purpose if you want. Open up the Developer Console (F12 in most browsers) and type in 
`window['dep-graph-releaser-gui'].failAfter=5` and hit Enter. The 5th command which is triggered will now fail.

# Settings
Opens the settings where you can configure different things such as the `releaseId` or the `commitPrefix`.


