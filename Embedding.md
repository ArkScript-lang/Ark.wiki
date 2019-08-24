ArkScript was designed to be easily embedded into C++ applications, so here you go!

# Adding Ark to your project

If you are building the project with CMake:
* if you don't want a Ark.exe: `set(ARK_BUILD_EXE 0)`
* if you don't want to build the benchmarks: `set(ARK_BUILD_BENCHMARK 0)`
* if you don't want to build the modules: `set(ARK_BUILD_MODULES 0)`
* add this line to your main CMakeLists.txt: `add_subdirectory(ark-directory)` (put the path to the ArkScript directory, where a CMakeLists.txt is)
* add the include/Ark directory to your includes: `include_directories(ark-directory/include)`
* link your project to the lib produced by Ark: `target_link_library(${PROJECT_NAME} PUBLIC ArkReactor)` (modify the privacy according to what you chosed in your project)
* you're good to go! Everything you need while be available through `#include <Ark/Ark.hpp>`

If you are **not** building the project with CMake: download CMake, create a CMakeLists.txt for your project, and go to step 1.

# Using Ark

An example is often worth a thousand words:

```cpp
#include <Ark/Ark.hpp>

int main()
{
    // virtual machine with debug mode turned off, use Ark::VM_debug if you need the debug mode
    // basically, Ark::VM = Ark::VM_t</* debug */ false> and Ark::VM_debug = Arm::VM_t<true>
    Ark::VM vm;
    vm.doFile("myfile.ark");  // will automatically compile the file if needed,
                              // and run it if there were no lexer/parser/compiler error(s)
    
    // if you just want to run a precompiled bytecode file:
    vm.feed("mybytecode.arkc");
    vm.run();

    /*
        both doFile and run invoke the private method safeRun,
        so if the virtual machine is to crash, it will stop, and
        display the errors in the shell, with a bit of context
    */

    // to run an Ark function from C++ code and retrieve the result:
    // we will say the code is (let foo (fun (x y) (+ x y 2)))
    auto value = vm.call("foo", 5, 6.0);
    std::cout << value << "\n";  // displays 13

    return 0;
}
```

----

[Previous](Bytecode)