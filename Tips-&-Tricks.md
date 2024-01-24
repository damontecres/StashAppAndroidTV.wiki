# Tips & Tricks

## General playback issues

If scenes don't seem to play right or the controls don't respond like you expect, try following these steps:

1. Ensure you are using the ExoPlayer added in [#62](https://github.com/damontecres/StashAppAndroidTV/pull/62)
    1. Settings->Which player to use for playback
2. Try different Stream options in settings
    a. HLS & DASH usually work best
3. Try forcing a transcode with the `Play with Transcoding` button

Still having issues? [File an issue](https://github.com/damontecres/StashAppAndroidTV/issues/new/choose) with details including the file's video codec, audio codec, resolution, etc.

## Scene audio plays, but not video (or vice versa)

This probably means that the server is providing a direct play stream, but the device lacks support to decode either the video or audio stream.

You can try forcing a transcode with the `Play with Transcoding` button.

See also [#59](https://github.com/damontecres/StashAppAndroidTV/issues/59).

## I can't submit the server URL when using a remote phone app

See [this issue](https://github.com/damontecres/StashAppAndroidTV/issues/63#issuecomment-1908428845) for some possible workarounds.