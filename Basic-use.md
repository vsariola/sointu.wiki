To compose a song with Sointu, you first need to make your instruments using the instrument editor.

Then, if you run Sointu as a VSTI plugin, you can compose the song in your VSTI host, and once done, hit "Record", play the song from the VSTI host side. Once it is done, hit Record again to stop recording. Sointu will reconstruct order list and patterns from the MIDI events received between starting and stopping recording.

Alternatively, you can compose the song entirely using the integrated tracker in Sointu. In this case, in the order list, you define what patterns appear in which order in the song, and then use the pattern editor to edit the contents of these patterns.

Here's a quick overview of the user interface.

![sointu](https://github.com/vsariola/sointu/assets/5684185/ffacefb7-51a8-4d9d-b0d8-4448ae706ea8)

# Keyboard shortcuts

| Key    | Effect                    |
|--------|---------------------------|
| <      | Octave down               |
| >      | Octave up                 |
| Space  | Toggle playing            |
| F1     | Focus order editor        |
| F2     | Focus track editor        |
| F3     | Focus instrument editor   |
| F5     | Play with cursor tracking |
| F6     | Play without tracking     |
| F8     | Stop playing              |
| Ctrl-C | Copy                      |
| Ctrl-V | Paste                     |
| Ctrl-N | New song                  |
| Ctrl-O | Open song                 |
| Ctrl-S | Save song                 |
| Ctrl-X | Cut                       |
| Ctrl-Y | Redo                      |
| Ctrl-Z | Undo                      |