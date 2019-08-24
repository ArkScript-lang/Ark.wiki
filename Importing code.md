Very often we want to be able to write reusable code, to avoid doing the same thing for every new projects. Thus, we need to be able to import a file as Ark code, because nobody wants to have a single file of 10234 lines where every function you need is copied and pasted.

We can import another ArkScript file with the function `import`: `(import "file.ark")`. It will copy the content of `file.ark` if it wasn't imported yet into your file when compiling it.

We can import C++ Ark plugins using `import` as well, the function knows what to do based on the extension of the file. Example: `(import "libsfml.so")`.

The path to the file to import is relative to the path of the file being executed.

----

[Previous](Functions-and-closures) - [Next](Ark-standard-library)