
------------
### Get boost:

You need `boost 1.62.0`, binary release: [boost_1_62_0-msvc-10.0-32.exe](https://sourceforge.net/projects/boost/files/boost-binaries/1.62.0/boost_1_62_0-msvc-10.0-32.exe/download) 

Install to Program Files.

------------

Binary release, because it has `lib32-msvc-10.0\` dir with pre-built libraries.

If you ever decide to change boost version or location, just edit all .vcxproj files.

------------

### Build pelib
- make empty dir `pelib\lib\`
- open VS Command Promp at `pelib\sources\` and run `nmake makefile.vc7`

------------

### Build solution
Open `vs2010/Stellaris_WinXP_fix.sln` and build `Release` configuration.