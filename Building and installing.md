# From source

## Windows

Requirements:
- Windows 10 x64
- Visual Studio 15 2017
- SFML 2.5 for Visual Studio 15 2017 x64

Commands:
```shell
# if you don't need the modules, you can avoid the SFML_DIR and the ARK_BUILD_MODULES defines
PS> cmake -Bbuild -DARK_BUILD_EXE=1 -DSFML_DIR="path/to/SFML-2.5.x/lib/cmake/SFML" -DARK_BUILD_MODULES=1 -G "Visual Studio 15 Win64"
PS> cmake --build build --config Release
PS> cmake --install build --config Release
```

## Linux

Requirements:
- g++ 9
- 64 bits computer
- SFML 2.5

Commands:
```shell
# if you don't need the modules, you can avoid the SFML_DIR and the ARK_BUILD_MODULES defines
PS> cmake -Bbuild -DARK_BUILD_EXE=1 -DSFML_DIR="path/to/SFML-2.5.x/lib/cmake/SFML" -DARK_BUILD_MODULES=1 -G "Visual Studio 15 Win64"
PS> cmake --build build --config Release
PS> cmake --install build --config Release
```

# From a release

## Windows

## Linux