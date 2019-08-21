Welcome to the ArkScript wiki!

Here you will find all the useful resources to start developing scripts in ArkScript.

*Nota bene*: you might find *Ark* and *ArkScript* in these pages: they are the same thing

1. The language
    1. [Introduction](Introduction.md)
    1. []()
    1. Ark standard library
        1. []()
1. The Virtual Machine
    1. [Bytecode specification](Bytecode.md)
    1. [Embedding](Embedding.md) Ark in a C++ project
1. [Building and installing](BuildInstall.md)
1. Project documentation
    1. Compiler/
        1. [BytecodeReaderhpp](DocBytecodeReader.md)
        1. [Compiler.hpp](DocCompiler.md)
        1. [Instructions.hpp](DocInstructions.md)
        1. [Value.hpp](DocCValue.md)
    1. Parser/
        1. [Lexer.hpp](DocLexer.md)
        1. [Node.hpp](DocNode.md)
        1. [Parser.hpp](DocParser.md)
    1. VM/
        1. [Closure.hpp](DocClosure.md)
        1. [FFI.hpp](DocFFI.md)
        1. [Frame.hpp](DocFrame.md)
        1. [Plugin.hpp](DocPlugin.md)
        1. [Types.hpp](DocTypes.md)
        1. [Value.hpp](DocValue.md)
        1. [VM.hpp](DocVM.md)
    1. [Ark.hpp](DocArk.md)
    1. [Constants.hpp.in](DocConstants.md)
    1. [Exceptions.hpp](DocExceptions.md)
    1. [Log.hpp](DocLog.md)
    1. [Utils.hpp](DocUtils.md)
1. Projects using Ark
    1. [GameEngine2](https://gitlab.com/42facts/engine): a C++ game engine based on the SFML, providing multiple scripting languages (including ArkScript)