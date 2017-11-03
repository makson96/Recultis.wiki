This article is for Recultis 2.x

The directory structure of Recultis is present on this picture:

![Directory design](https://github.com/makson96/Recultis/raw/master/assets/design/dir_structure.png)

In "~/recultis" directory are three directories:
- "games": in this directory there is game data downloaded by steamcmd or other tool and binary downloaded from Launchpad build server. They are processed in such a way that they can work together. What is more, the game launcher sets following environment variables: RECULTIS_RUNTIME=$HOME/.recultis/runtime/recultiX LD_LIBRARY_PATH=$RECULTIS_RUNTIME:$RECULTIS_RUNTIME/custom MONO_PATH=$RECULTIS_RUNTIME/mono/4.5 OSG_LIBRARY_PATH=$RECULTIS_RUNTIME/osgPlugins .
- "runtime": in this directory there are "recultisX" directoris, where "X" represent Recultis major version number and is also corresponding to Ubuntu version, which is used on Launchpad build server (for example "2" correspond to Ubuntu 16.04). In "recultisX" directory are libraries and symlinks for them, which will be used by game binary. What is more, there is also "custom" directory in which are libraries customly build for Recultis on Launchpad Server. They are mostly needed if game requires newer library then in base build server system.
- "shops": in this directory, there are binary tools required to download game data from game distribution platform (for example steamcmd). Those binaries can use libraries from "lib" if needed.