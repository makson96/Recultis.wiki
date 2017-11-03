This article is for Recultis 2.x

The directory structure of Recultis is present on this picture:

![Directory design](https://github.com/makson96/Recultis/raw/master/assets/design/dir_structure.png)

In "~/recultis" directory are three directories:
- "games": in this directory there is game data downloaded by steamcmd or other tool and binary downloaded from Launchpad build server. They are processed in such a way that they can work together. What is more, the game launcher sets following environment variables: RECULTIS_RUNTIME=$HOME/.recultis/runtime/recultiX LD_LIBRARY_PATH=$RECULTIS_RUNTIME:$RECULTIS_RUNTIME/custom MONO_PATH=$RECULTIS_RUNTIME/mono/4.5 OSG_LIBRARY_PATH=$RECULTIS_RUNTIME/custom/osgPlugins .
- "runtime": in this directory there are "recultisX" directoris, where "X" represent Recultis major version number and is also corresponding to Ubuntu version, which is used on Launchpad build server (for example "2" correspond to Ubuntu 16.04). In "recultisX" directory are libraries and symlinks for them. Libraries in this directory includes: ... There is also "custom" directory in which are libraries customly build for Recultis on Launchpad Server, those libraries include: SDL2, libbullet, openscenegraph. There is also "mono" directory in which there is mono interpreter and directories with mono libraries named for example "4.5". All runtime is collected into single package "recultis-runtime" on Launchpad Server and installed and updated by Recultis.
- "shops": in this directory, there are binary tools required to download game data from game distribution platform (for example steamcmd). Every shop has its own directory which contains tools required by it. Those binaries can use libraries from "runtime" if needed.