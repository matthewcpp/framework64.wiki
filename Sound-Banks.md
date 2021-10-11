Sound banks are collections of sound effect files.  These files are sourced from OGG, FLAC, or AIFF files.

For Nintendo64, conversion is provided by the [framework64 Audio Container](https://github.com/matthewcpp/framework64-audio-container).  Additional information is provided in the README for that repo.

When specifying sound banks in the asset manifest the following properties are supported:
Property | Required | Description
-------|----------|------------
dir | yes | path to a directory containing sound files that will be bundles into a sound bank
name | yes | name to use for this sound bank in the asset header file.

Sample Sound Bank Manifest entry:
```json
{
    "name": "soundbank1",
    "dir": "sound_effects/bank1"
}
```