You can either:

  1) Download the latest build from the master branch from the [actions](https://github.com/vsariola/sointu/actions) (find workflow "Binaries" and scroll down for .zip files containing the artifacts. We are relatively disciplined in what gets merged to the master branch (all features live first in feature branches / pull requests), so this option is usually a perfectly safe. **Note:** You have to be logged into Github to download artifacts!

 or

  2) Download the prebuilt release binaries from the [releases](https://github.com/vsariola/sointu/releases).

Then just run one of the executables or, in the case of the VST plugins library files, copy them wherever you keep you VST2 plugins.

The pre 1.0 version tags are mostly for reference: no backwards compatibility will be guaranteed while upgrading to a newer version. Backwards compatibility will be promised from 1.0 onwards.

**Uninstallation**: Sointu stores various data (e.g. customized key bindings and recovery files) in OS-specific folders e.g. `AppData/Roaming/Sointu` on Windows. For clean uninstall, delete also this folder. See [here](https://pkg.go.dev/os#UserConfigDir) where to find those folders on other platforms.

