This short guide will cover some of the major changes between Ultimate Replay versions 2.0 and 3.0, and what changes you may need to make when upgrading an existing project. 

# Setup Replay Objects

Setting up replay objects in version 3.0 is almost identical to version 2.0, where most users will use the tools menu to quickly setup game objects in the scene or prefabs. The only minor changes you may notice is that some componenets may be named slightly differently, and the menu may also be organised in a different way.

![](https://github.com/TrivialInteractive/Ultimate-Replay-3.0-Samples/blob/dc2a27328e2fe9ae9c0c8dbb2bac54d9bcf8b423/Images/Wiki/MigrationGuide/ToolsMenu.png)

You will see that the components are added to the game object in much the same way as version 2.0, and no further setup is required for non-prefab objects. Note that replay component inspectors may appear different.

![](https://github.com/TrivialInteractive/Ultimate-Replay-3.0-Samples/blob/8bceda583f5bd24ed974064f68f2c0a9660e18f1/Images/Wiki/MigrationGuide/ReplayComponents.png)


# Setup Replay Prefabs

Replay prefabs are slightly different in version 3.0 because the replay system now supports `Object lifecycle Providers` which are special scripts that manage the creation and destruction of a particular replay object instance during playback.

Open the replay settings window as done in previous version via the menu `Tools -> Ultimate Replay 3.0 -> Settings` and then select the `Prefabs` tab. You will see a list view with the options to `AddPrefab`, `AddResources` and `AddCustom` lifecycle providers. The button you use will depend upon where the prefab is located, but for most users `AddPrefab` will be suitable. 

_If you have a replay object located inside the `Resources` folder then you would likley want to use `AddResources` option which can lazy load the asset on demand. `AddCustom` is more advanced and will be covered in a dedicate topic._

![](https://github.com/TrivialInteractive/Ultimate-Replay-3.0-Samples/blob/bc2d32ed2a61e11f1c70099b160e22c783ab022f/Images/Wiki/MigrationGuide/PrefabSettings.png)

You will see that there is now a slot to drop your Replay Object into, as well as the option to enable or disable pooling.

_Ultimate Replay 3.0 now has built in support for pooling using `UnityEngine.Pool` namespace, and is enabled by default for optimial performance. Custom pooling implementations can be used by creating a custom lifecycle provider, to be covered in a future topic_

# Replay Controls

The replay controls UI that is useful for quick testing or as a base to expand upon is much the same in terms of functionality between version. The main difference is that for version 3.0 , the UI is now implemented with UGui rather than the legacy Gui. There is no other real difference to mention apart from the fact that the new ReplayControls prefab will require an event system to be in the scene in order to function correctly, just like any other UGui components. 
The ReplayControls script will give out a useful warning though if there is no event system present so you aren't left wondering why the buttons are not responding. 

As in the previous version, you can add the default ReplayControls ui to your current scene using the menu `Tools -> Ultimate Replay 3.0 -> Replay Controls`

![](https://github.com/TrivialInteractive/Ultimate-Replay-3.0-Samples/blob/e55e3f7867167dddc24e4cf134fd3f78ba0d02e8/Images/Wiki/MigrationGuide/ReplayControls.png)

# Replay Manager API

The other main change for version 3.0 is the ReplayManager API which is the main part of the asset that you will use when scripting your game. The previous version of Ultimate Replay used the `ReplayHandle` concept to represent a specific record or replay operation. 
Version 3.0 has now been redesigned to be more object oriented and user friendly, so replay handles are no longer a thing. Instead when you start a replay operation using either `ReplayManager.BeginRecording` or `ReplayManager.BeginPlayback`, you will now get either a `ReplayRecordOperation` or `ReplayPlaybackOperation` object back in return. From that object you can access all information associated with the replay operation. here are some quick examples:

### Start recording example
A quick example to show the differences between versions when starting a new record operation.

**Ultimate Replay 2.0**
```cs
// Create some storage
ReplayStorageTarget storage = new ReplayMemoryTarget();

// Start recording
ReplayHandle recordHandle = ReplayManager.BeginRecording(storage);
```

**Ultimate Replay 3.0**
```cs
// Create some storage
ReplayStorage storage = new ReplayMemoryStorage("MyReplay");

// Start recording
ReplayRecordOperation recordOp = ReplayManager.BeginRecording(storage);
```

### Seek playback example
A quick example to show the differences between versions when starting a new playback operation and then seeking to a specific time offset.

**Ultimate Replay 2.0**
```cs
ReplayStorageTarget storage = ...

// Start playback
ReplayHandle playbackHandle = ReplayManager.BeginPlayback(storage);

// Seek to specified time (5 seconds)
ReplayManager.SetPlaybackTime(playbackHandle, 5f);
```

**Ultimate Replay 3.0**
```cs
ReplayStorage storage = ...

// Start playback
ReplayPlaybackOperation playbackOp = ReplayManager.BeginPlayback(storage);

// Seek to specified time (5 seconds)
playbackOp.SeekPlayback(5f);
```

You can see from the above examples that version 3.0 no longer uses ReplayHandle's but instead uses replay operations which we think is more intuitive and easier for beginners to understand. Similarly to the above, all other record and replay operations that you would expect such as `pause, resume, playback time, playback timescale`, and more can be accessed via the `ReplayRecordOperation` and `ReplayPlaybackOperation` objects respectivley.

For further information on changes to API's, continue with the [API Migration Guide](https://github.com/TrivialInteractive/Ultimate-Replay-3.0-Samples/wiki/Migration-Guide-API-(2.0-%E2%80%90-3.0))

For further code examples check out the [getting started](https://github.com/TrivialInteractive/Ultimate-Replay-3.0-Samples/wiki/Getting-Started) section