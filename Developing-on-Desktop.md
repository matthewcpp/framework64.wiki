### Developing on Desktop

This page will get you started developing for desktop.  You will need to have VSCode, Docker, Node.js and CMake installed on your system.

#### Environment Setup

Clone and bootstrap vcpkg using the following commands

```shell script
git clone https://github.com/microsoft/vcpkg.git /some/path/to/vcpkg
cd /some/path/to/vcpkg
./bootstrap-vcpkg.sh
```

#### Mac OS
Ensure that you have homebrew installed.  Install the needed dependency:
```shell script
brew install pkg-config
```
Set an environment variable with the path to vcpkg:
1. Open the file: `~/.zshenv` in a text editor.  Create it if it does not already exist.
1. Add the line: `export VCPKG_DIR=/path/to/vcpkg` to the bottom of the file.
1. Update environment variables: `source ~/.zshenv`