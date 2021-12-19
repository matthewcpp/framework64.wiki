### Configure Visual Studio Code
Ensure that you have the [Remote Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) and [Cmake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools) extensions installed.

### Configure the Development Container
From the root of the framework64 repo copy `config/n64.modensdk/n64.modernsdk.devcontainer.json` to `.devcontainer.json` in the root of your repo.

### Build assets

Begin by building the assets.  From the repository main directory run the following command:
```shell script
npm run prepare-n64-assets
```

### Building with Visual Studio Code:
1. Open up the repository root folder in Visual Studio Code.  A popup should appear asking if you want to re-open this folder in the container.  Select yes and the window should reload.  This may take a while the first time you open the project as the container will need to be pulled from dockerhub and the required plugins installed into it.  
[[images/n64-vscode-devcontainer.png]]
1. Ensure that the CMake kit is set to unspecified if it is not already.  The kit can be changed by clicking the kit selection button on the status bar. The icon is a crossed screwdriver and wrench.  
[[images/n64-vscode-kit-selection.png]]
1. Set the CMake Variant to Debug + N64-libultra.  The build variant can be changed by clicking on the icon of a 'i' with a circle around it.  
[[images/n64-vscode-varaint-selection.png]]
1. Bring up VS Code Command Palette (`Ctrl/Cmd + Shift + P`) and run CMake: configure
1. The build target my default to ``[ALL_BUILD]`.  You can leave this selected to build everything or click that button to select an individual target to build.

All roms will be placed in the `build_n64/bin` directory.