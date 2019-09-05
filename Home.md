Welcome to the ArkScript wiki!

Here you will find all the useful resources to start developing scripts in ArkScript.

*Nota bene*: you might find *Ark* and *ArkScript* in these pages: they are the same thing

1. The language
    1. [Introduction](Introduction)
        1. [Using the command line](Introduction#using-the-command-line)
        1. [Comments](Introduction#comments)
        1. [Numbers](Introduction#numbers)
        1. [Booleans](Introduction#booleans)
        1. [Strings](Introduction#strings)
        1. [Lists](Introduction#lists)
        1. [Variables](Introduction#variables)
        1. [Displaying text in the terminal](Introduction#displaying-text-in-the-terminal)
    1. [Creating your first program](Creating-your-first-program)
        1. [Understanding blocs](Creating-your-first-program#understanding-blocs)
            1. [Shortcuts](Creating-your-first-program#shortcuts)
        1. [Hello world](Creating-your-first-program#hello-world)
    1. [Control flow](Control-flow)
        1. [Conditions](Control-flow#conditions)
        1. [Loops](Control-flow#loops)
    1. [Functions and closures](Functions-and-closures)
        1. [Syntax of functions](Functions-and-closures#syntax-of-functions)
        1. [Returning a value](Functions-and-closures#returning-a-value)
        1. [Dynamic scopes](Functions-and-closures#dynamic-scopes)
        1. [Closures](Functions-and-closures#closures)
    1. [Importing code](Importing-code)
    1. [Ark standard library](Ark-standard-library)
        1. [Mathematics](Ark-standard-library#mathematics)
        1. [Comparison](Ark-standard-library#comparison)
        1. [Lists and strings](Ark-standard-library#lists-and-strings)
        1. [Miscellanous](Ark-standard-library#miscellanous)
        1. [IO](Ark-standard-library#io)
1. The Virtual Machine
    1. [Bytecode specification](Bytecode)
    1. [Embedding](Embedding) Ark in a C++ project
        1. [Adding Ark to your project](Embedding#adding-ark-to-your-project)
        1. [Using Ark](Embedding#using-ark)
            1. [Adding your own functions in Ark](Embedding#adding-your-own-functions-in-ark)
            1. [Details on the Value type](Embedding#details-on-the-value-type)
        1. [Creating plugins](Embedding#creating-plugings)
1. Contributing
    1. [Building and installing](Building-and-installing)
        1. [From source](Building-and-installing#from-source)
        1. [From a release](Building-and-installing#from-a-release)
    1. [Coding guidelines](Coding-guidelines)
        1. [Coding in Ark](Coding-guidelines#coding-in-ark)
1. Project documentation
    1. Compiler/
        1. [BytecodeReaderhpp](DocBytecodeReader)
        1. [Compiler.hpp](DocCompiler)
        1. [Instructions.hpp](DocInstructions)
        1. [Value.hpp](DocCValue)
    1. Parser/
        1. [Lexer.hpp](DocLexer)
        1. [Node.hpp](DocNode)
        1. [Parser.hpp](DocParser)
    1. VM/
        1. [Closure.hpp](DocClosure)
        1. [FFI.hpp](DocFFI)
        1. [Frame.hpp](DocFrame)
        1. [Plugin.hpp](DocPlugin)
        1. [Types.hpp](DocTypes)
        1. [Value.hpp](DocValue)
        1. [VM.hpp](DocVM)
    1. [Ark.hpp](DocArk)
    1. [Constants.hpp.in](DocConstants)
    1. [Exceptions.hpp](DocExceptions)
    1. [Log.hpp](DocLog)
    1. [Utils.hpp](DocUtils)
1. Projects using Ark
    1. [GameEngine2](https://gitlab.com/42facts/engine): a C++ game engine based on the SFML, providing multiple scripting languages (including ArkScript)
    1. [Arkscript-Calculator](https://github.com/Natendrtfm/Arkscript-Calculator): a simple calculator in Ark