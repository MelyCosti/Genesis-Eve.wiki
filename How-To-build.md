This is the how to build page

##  Build environment
you need : 
* Visual studio 2022
* python 3 (version > 3.10)
* nsis if you want to package and distribute with : 
* * **INetC **(https://londoncitysl.com/genesis/dependencies/nsis/INetC.dll)
* * **nsis7z **(https://londoncitysl.com/genesis/dependencies/nsis/nsis7z.dll) 
* * **StdUtils **(https://londoncitysl.com/genesis/dependencies/nsis/StdUtils.dll --output /tmp/nsis/StdUtils.dll and https://londoncitysl.com/genesis/dependencies/nsis/StdUtils.nsh --output /tmp/nsis/StdUtils.nsh)

Copy the nsis dlls in C:/Program Files (x86)/NSIS/Plugins/x86-unicode/
and the nsh in C:/Program Files (x86)/NSIS/Include/


Install the following python package : 
**pip install autobuild llbase**

## Download dependencies
Download dependencies here and unzip the content in c:\temp\ on your build machine
https://londoncitysl.com/genesis/dependencies/public/public_depencies.zip


## Prepare the build for test version
with a CMD window (not powershell window), in the Genesis-Eve folder, run 
`_autobuild configure -cRelease -A64 -- -DUSE_FMODSTUDIO:BOOL=ON -DVIEWER_CHANNEL_BASE="Genesis" -DVIEWER_CHANNEL_TYPE=Test'_`
or
`_autobuild configure -cRelease -A64 -- -DVIEWER_CHANNEL_BASE="Genesis" -DVIEWER_CHANNEL_TYPE=Test'_`
if you don't have a fmodstudio license

## compiling and building
with a CMD window (not powershell window), in the Genesis-Eve folder, run
`autobuild build --no-configure -cRelease -A64`
