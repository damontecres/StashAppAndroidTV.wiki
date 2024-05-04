# General playback issues

If scenes don't seem to play right or the controls don't respond like you expect, try following these steps:

1. Ensure you are using the ExoPlayer added in [#62](https://github.com/damontecres/StashAppAndroidTV/pull/62)
    1. Settings->Which player to use for playback
    2. This is the only option starting with `v0.2.0`
2. Try different Stream options in settings
    1. HLS & DASH usually work best
3. Try forcing a transcode with the `Play with Transcoding` button
    1. Find this on the scene details view by navigating down a few times to the `Actions` list

Still having issues? [File an issue](https://github.com/damontecres/StashAppAndroidTV/issues/new/choose) with details including the file's video codec, audio codec, resolution, etc.

# Scene audio plays, but not video (or vice versa)

This probably means that the server is providing a direct play stream, but the device lacks support to decode either the video or audio stream.

You can try forcing a transcode with the `Play with Transcoding` button.

See also [#59](https://github.com/damontecres/StashAppAndroidTV/issues/59).

# I can't submit the server URL when using a remote phone app

See [this issue](https://github.com/damontecres/StashAppAndroidTV/issues/63#issuecomment-1908428845) for some possible workarounds.

# Connection problems with a large server

If you have a Stash server with a _lot_ of items (more than ~50,000-100,000 items, but can vary!), queries may take longer than the default 15 second timeout.

You can try adjusting the advanced setting `Network timeout in seconds` ([#253](https://github.com/damontecres/StashAppAndroidTV/pull/253)), to increase or remove the network timeout.

Additionally, consider disabling `Show position footer on grids` ([#200](https://github.com/damontecres/StashAppAndroidTV/pull/200)) in advanced settings as well. When this is enabled, lots of items have to be scanned which can be slow if there are a lot. It also increases memory usage.