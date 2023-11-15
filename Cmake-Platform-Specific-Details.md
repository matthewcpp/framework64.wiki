This document describes the structure of the top level cmake files which correspond to each supported platform.

### Adding A new Platform

Supporting a new platform will usually involve the creation of a new toolchain or platform specific include file.  In addition to any platform specific setup this file should define the following two functions:

#### configure_platform.cmake

This file contains platform specific configuration logic such as setting toolchain files or including other platform specific cmake file.  This file is automatically included before any `project` call is made.

#### configure_core_library

This function should perform all platform specific configuration of the framework64 library.  This is a good place to set options that all games will inherit as part of their build process.

This function should perform the following tasks: 
- Ensure that the asset include directory is set on the framework64 target via `target_include_directories`
- Define the `FW64_PLATFORM_IS_64_BIT` if applicable.


#### create_game

This function performs all of the platform specific work to configure the creation of an individual game.  In its implementation it should perform a `target_link_libraries` call to (at a minimum) the framework64 target.  Additional platform specific pre and post build steps should be configured in this function.

This function should ensure that the platform specific main file is compiled into the game.