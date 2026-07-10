Once you have composed your song.yml, you need to first compile it into an .asm file with sointu-compile, which can then be compiled with nasm into an object file. For example on Windows:

```
sointu-compile -arch=386 song.yml
nasm -f win32 song.asm
```

Note most 4k intros are 32-bit code (`-arch=386`) instead of 64-bit code (`-arch=amd64`), but Sointu defaults to platform architecture if the architecture is not explicitly defined. Thus, usually you want use the `-arch=386` parameter for Sointu and `-f win32` parameter for nasm. This gives you a object file (.o on linux or .obj on Windows) that you need to link with your program.

While compiling, sointu-compile also gives a song.h file, which is the header file you need to include in your code.

There is usually a single function, `void su_render_song(SUsample *buffer);` which you need to call to render the song into a buffer. `SUsample` is usually just float (the header has `typedef float SUsample;`), but sointu can also be configured to produce 16-bit integer samples.

The length of the buffer should be at least `SU_BUFFER_LENGTH`, which is defined as `SU_LENGTH_IN_SAMPLES * SU_CHANNEL_COUNT` i.e. the buffer should be something like `SUsample sound_buffer[SU_BUFFER_LENGTH];`.

## Loading samples from gm.dls file

If you have used samples from gm.dls file, you need to call `su_load_gmdls();` before `su_render_song();` Sointu is kind enough to define `SU_LOAD_GMDLS` if you need to do so, so you can safely add the following lines to your code:

```
#ifdef SU_LOAD_GMDLS
su_load_gmdls();
#endif // SU_LOAD_GMDLS
```

## Playback

The buffer can now be played back using various platform specific mechanisms e.g. by using `mmsystem.h` or `dsound.h` on Windows, or `alsa/asoundlib.h` on Linux. See [examples/code/C](https://github.com/vsariola/sointu/tree/master/examples/code/C) for complete examples how to playback a song.

## Reading song data in code

Data from specific instruments can be read using the _sync buffer_.

The sync buffer contains signals from `sync` modules placed on the instrument - one signal per voice. (So for example, if there is an instrument with one `sync` module and 3 voices, the sync buffer will have 3 different signals.)

The sync buffer can be accessed via code using the extern variable `syncBuf`, like this:

```cpp
extern "C"
{
    float syncBuf[SU_SYNCBUFFER_LENGTH];
}
```

For each signal, the sync buffer contains one value for every 256 samples.  
The values are laid out like this:

```
[signal 0 sample 0, signal 1 sample 0, ... signal n sample 0, signal 0 sample 256, signal 1 sample 256, ...]
```

Here's some sample code for accessing a sync value from the buffer:

```cpp
int syncIndex = (currentSample >> 8) * SU_NUMSYNCS;
int syncValue0 = syncBuf[syncIndex];
int syncValue3 = syncBuf[syncIndex + 3];
```
