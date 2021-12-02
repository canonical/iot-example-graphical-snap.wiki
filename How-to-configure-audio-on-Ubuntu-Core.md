It is technically possible to use audio playback on Ubuntu Core, but Ubuntu Core itself does not provide an [audio-playback](https://snapcraft.io/docs/audio-playback-interface) slot.

There's an old, unmaintained [pulseaudio](https://snapcraft.io/pulseaudio) snap that can (on it's `beta` channel) provide this slot. There's some discussion of this here [Snapd has no slot named “audio-playback”](https://forum.snapcraft.io/t/snapd-has-no-slot-named-audio-playback/25823).

There's also some work been done on an updated [pulse-server](https://github.com/ogra1/pulse-server/) but that doesn't (yet) appear in the snap store.

The simplest alternative at this time is to include the audio userspace in your own snap directly. (The above will show most of the parts needed.)