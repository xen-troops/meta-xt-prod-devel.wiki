**Work in progress.**

This document is very draft and contains just list of notes.

## In domD
Check presence of audio devices
```
ls -la /dev/pcm*
```

Check that devices are visible to ALSA
```
aplay -l
```

Check playback
```
cat /dev/urandom | aplay -f S24_LE -c 2
```

Check volume settings
```
amixer -c0 set "DVC Out" 1%
```
Pay attention that value higher than 3% results in audio distortions.