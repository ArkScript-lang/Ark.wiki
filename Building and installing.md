# From source

## Windows

Requirements:
- Windows 10 x64
- Visual Studio 15 2017
- SFML 2.5 for Visual Studio 15 2017 x64

Commands:
```bash
# if you don't need the modules, you can avoid the SFML_DIR and the ARK_BUILD_MODULES defines
PS> cmake -Bbuild -DARK_BUILD_EXE=1 -DSFML_ROOT="path/to/SFML-2.5.x/lib/cmake/SFML" -DARK_BUILD_MODULES=1 -G "Visual Studio 15 Win64"
PS> cmake --build build --config Release
PS> cmake --install build --config Release  # might need administrator rights
```

## Linux

Requirements:
- g++ 9
- 64 bits computer
- SFML 2.5

Commands:
```bash
# if you don't need the modules, you can avoid the SFML_DIR and the ARK_BUILD_MODULES defines
~/ark$ cmake -Bbuild -DARK_BUILD_EXE=1 -DSFML_ROOT="path/to/SFML-2.5.x/lib/cmake/SFML" -DARK_BUILD_MODULES=1 -G "Visual Studio 15 Win64"
~/ark$ cmake --build build --config Release
~/ark$ sudo cmake --install build --config Release  # needs administrator rights to install under /usr/bin
```

# From a release

*Nota bene*: the parts about where the Ark standard library should be installed is required only if you plan to use Ark as an independant language, not as a scripting language for your projects. Also, note that it's not mandatory, since you can tell the ArkVM where your Ark standard library is installed using `-L <path>` or `--lib <path>`.

## Windows

Download the `ark-win64.zip` and the `lib.zip` from the release, and unpack them under `C:/Program Files (x86)/Ark`.

The files from the `ark-win64.zip` archive should be put in a `bin/` folder, the lib should be in a `lib/` folder. Just add `C:/Program Files (x86)/Ark/bin` to your path and you're good to go!

## Linux

Download the `ark-linux64.zip` and the `lib.zip`. You can put the binaries from the first archive anywhere you want, as long as you add it to your path (in your BASHRC for example). The lib should be installed under `/usr/local/share/.Ark/lib`.