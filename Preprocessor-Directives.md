* **ULTIMATEREPLAY_REPLAYIDENTITY_32BIT** - Force the replay system to use 32-bit for replay identity storage (16-bit by default). 
* **ULTIMATEREPLAY_UNSAFE** - Allow Ultimate Replay to make use of unsafe code for some minor performance optimizations (Must also enable `Allow unsafe code` for `UltimateReplay` assembly definition found in `Assets/Ultimate Replay 3.0/Scripts/Runtime`).
* **ULTIMATEREPLAY_TRIAL** - Used to impose trial version restrictions. Not recommended for most users.
* **ULTIMATEREPLAY_DEBUG** - Used to provide additional debug information to help debugging issues with Ultimate Replay. Not recommended for most users.
* **ULTIMATEREPLAY_DEV** - Used to enable features to aid with development of Ultimate Replay. Not recommended for most users.  <br><br>


* **ULTIMATEREPLAY_ENABLE_JSON** - Enable support for json replaying using json files and streams (Requires Json.Net to be installed [com.unity.nuget.newtonsoft-json@3.0](https://docs.unity3d.com/Packages/com.unity.nuget.newtonsoft-json@3.0/manual/index.html)).  <br><br>


* **ULTIMATEREPLAY_DISABLE_THREADING** - Disable threading when streaming from file or IO stream. Enabled by default on WebGL (3.0.2 - newer)
* **ULTIMATEREPLAY_DISABLE_UNITYPOOL** - Disable the built-in Unity pool implementation and fall back to default instantiate/destroy behaviour. Not required to implement other pooling solutions but included in order to unofficially support older Unity versions where `UnityEngine.Pool` namespace was not available.
* **ULTIMATERPLAY_DISABLE_BSON** - Disable the built-in bson implementation which uses depreciated bson api. Usage of the depreciated api could cause compiler errors in strict compile environments, so this option can strip out the bson implementation to avoid issues.
* **ULTIMATEREPLAY_DISABLE_MIRROR** - When installed in a project with Mirror networking, ReplayBehaviour will automatically derive from NetworkBehaviour which may be undesirable in some cases. Use this option to prevent that behaviour. Ultimate Replay will stil be usable in conjunction with Mirror with this option enabled.