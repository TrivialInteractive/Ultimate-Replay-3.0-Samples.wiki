# Storage
The replay storage for version 3.0 has been renamed and the following list shows the naming changes made:
* `ReplayStorageTarget` (2.0)  ->  `ReplayStorage` (3.0)
* `ReplayMemoryTarget` (2.0)  ->  `ReplayMemoryStorage` (3.0)
* `ReplayFileTarget` (2.0)  ->  `ReplayFileStorage` (3.0)
* `ReplayStreamTarget` (2.0)  ->  `ReplayStreamStorage` (3.0)

The following field has been removed:
* `ReplayMemoryTarget.maxCombineIdenticalFramesDepth` (2.0, Removed)  ->  Not applicable in 3.0

The following methods have been removed
* `ReplayMemoryTarget.CreateTimeLimitedRolling(...)` (2.0, Removed)  ->  `new ReplayMemoryStorage(...)` (3.0, Use instead with optinal time parameter)
* `ReplayMemoryTarget.Clear()` (2.0, Removed)  ->  `ReplayMemoryStorage.Prepare(ReplayStorageAction.Discard)` (3.0, Use instead to achieve same behaviour)

# Scene
The following property has been removed from version 3.0:
* `ReplayScene.CurrentScene` (2.0, Removed)  ->  `ReplayScene.FromCurrentScene()` (3.0, Use instead)

# Replay Behaviour
The following method signature has been changed:
* `public override void OnReplayEvent(ushort, ReplayState)` (2.0, Changed)  ->  `protected override void OnReplayEvent(ushort, ReplayState)` (3.0, Use instead - Note `protected` modifier)

# Replay Recording
The following recording related methods/properties have been moved and should now be accessed via the `ReplayRecordOperation` object returned when calling `BeginRecording`. For this example we wil assume that `record` is an instance of `ReplayRecordOperation`:
* `ReplayManger.IsRecording(ReplayHandle)` (2.0, Moved method)  ->  `record.IsRecording` (3.0, Moved to property)
* `ReplayManager.IsRecordingPaused(ReplayHandle)` (2.0, Moved method)  ->  `record.IsRecordingPaused` (3.0, Moved to property)
* `ReplayManager.PauseRecording(ReplayHandle)` (2.0, Moved)  ->  `record.PauseRecording()` (3.0, Use instead)
* `ReplayManager.ResumeRecording(ReplayHandle)` (2.0, Moved)  ->  `record.ResumeRecording()` (3.0, Use instead)
* `ReplayManager.StopRecording(ref ReplayHandle)` (2.0, Moved)  ->  `record.StopRecording()` (3.0, Use instead)
* `ReplayManager.GetReplayStorageTarget(ReplayHandle)` (2.0, Moved)  ->  `record.Storage` (3.0, Moved to property)
* `ReplayManager.GetReplayScene(ReplayHandle)` (2.0, Moved)  ->  `record.Scene` (3.0, Moved to property)

# Replay Playback
The following playback related methods/properties have been moved and should now be accessed via the `ReplayPlaybackOperation` object returned when calling `BeginPlayback`. For this example we will assume that `playback` is an instance of `ReplayPlaybackOperation`:
* `ReplayManager.IsReplaying(ReplayHandle)` (2.0, Moved)  ->  `playback.IsReplaying` (3.0, Moved to property)
* `ReplayManager.IsPlaybackPaused(ReplayHandle)` (2.0, Moved)  ->  `playback.IsPlaybackPaused` (3.0, Moved to property)
* `ReplayManager.PausePlayback(ReplayHandle)` (2.0, Moved)  ->  `playback.PausePlayback()` (3.0, Use instead)
* `ReplayManager.ResumePlayback(ReplayHandle)` (2.0, Moved)  ->  `playback.ResumePlayback()` (3.0, Use instead)
* `ReplayManager.StopPlayback(ReplayHandle)` (2.0, Moved)  ->  `playback.StopPlayback()` (3.0, Use instead)
* `ReplayManager.SetPlaybackTime(ReplayHandle, float, PlaybackOrigin)` (2.0, Moved)  ->  `playback.SeekPlayback(float, PlaybackOrigin)` (3.0, Use instead)
* `ReplayManager.SetPlaybackTimeNormalized(ReplayHandle, float, PlaybackOrigin)` (2.0, Moved)  ->  `playback.SeekPlaybackNormalized(float, PlaybackOrigin)` (3.0, Use instead)
* `ReplayManager.GetPlaybackTime(ReplayHandle)` (2.0, Moved)  ->  `playback.PlaybackTime` (3.0, Moved to property)
* `ReplayManager.GetPlaybackTimeNormalized(ReplayHandle)` (2.0, Moved)  ->  `playback.PlaybackTimeNormalized` (3.0, Moved to property)
* `ReplayManager.GetPlaybackTimeScale(ReplayHandle)` (2.0, Moved)  ->  `playback.PlaybackTimeScale` (3.0, Moved to property)
* `ReplayManager.GetPlaybackDirection(ReplayHandle)` (2.0, Moved)  ->  `playback.PlaybackDirection` (3.0, Moved to property)
* `ReplayManager.[Set/Get]PlaybackTimeScale(ReplayHandle, float)` (2.0, Moved)  ->  `playback.PlaybackTimeScale` (3.0, Moved to property)
* `ReplayManager.[Set/Get]PlaybackDirection(ReplayHandle, PlaybackDirection)` (2.0, Moved)  ->  `playback.PlaybackDirection` (3.0, Moved to property)
* `ReplayManager.SetPlaybackEndRestoreSceneMode(ReplayHandle, bool)` (2.0, Moved)  ->  `playback.EndBehaviour` (3.0, Moved to property)
* `ReplayManager.[Add/Remove]PlaybackEndListener(ReplayHandle, Action)` (2.0, Moved)  ->  `playback.OnPlaybackEnd.[Add/Remove]Listener(Action)` (3.0, Moved to Unity event)