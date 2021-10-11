Sound banks are collections of music files.  These files are sourced from MIDI files.  Note: currently this process only supports instruments in the [N64 General Midi Collection](https://github.com/matthewcpp/framework64-audio-container/blob/main/fw64/n64_gm/n64_gm.ins)

For Nintendo64, conversion is provided by the [framework64 Audio Container](https://github.com/matthewcpp/framework64-audio-container).  Additional information is provided in the README for that repo.  For desktop build, the midi is synthesized to OGG during the build process.

When specifying music banks in the asset manifest the following properties are supported:
Property | Required | Description
-------|----------|------------
dir | yes | path to a directory containing midi files that will be bundles into a music bank
name | yes | name to use for this music bank in the asset header file.

Sample Sound Bank Manifest entry:
```json
{
    "name": "musicbank1",
    "dir": "music/bank1"
}
```