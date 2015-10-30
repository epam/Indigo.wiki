Table of Contents
=================

  * [Table of Contents](#table-of-contents)
  * [1 Overview](#1-overview)
  * [2 Header Files](#2-header-files)
    * [2.1 The #define Guard](#21-the-define-guard)
    * [2.2 Forward Declarations](#22-forward-declarations)
    * [2.3 Inline Functions](#23-inline-functions)
  * [3 Scoping](#3-scoping)
    * [3.1 Namespaces](#31-namespaces)



# 1 Overview 
General guide for writing C++ code for Indigo toolkit 
This guide is based on and takes most of approaches from [Google C++ guide](https://google.github.io/styleguide/cppguide.html)


# 2 Header Files
## 2.1 The #define Guard

All header files should have #define guards to prevent multiple inclusion. The format of the symbol name should be <PROJECT>_<PATH>_<FILE>_H_.

To guarantee uniqueness, they should be based on full name of header and **underscores**. For example, the file molecule/molecule_cool_component.h in should have the following guard:

``` cpp
    #ifndef __molecule_cool_component_h__
    #define __molecule_cool_component_h__
    ...
    #endif  // __molecule_cool_component_h__
```


## 2.2 Forward Declarations

Use forward declarations where possible. 

A "forward declaration" is a declaration of a class, function, or template without an associated definition.

* Forward declarations can save compile time, as #includes force the compiler to open more files and process more input.
* Forward declarations can save on unnecessary recompilation. #includes can force your code to be recompiled more often, due to unrelated changes in the header.

** Example **

``` cpp
    // reaction_auto_loader.h

    #include "base_cpp/array.h"
    #include "molecule/molecule_stereocenter_options.h"

    namespace indigo {

    class Scanner;
    class BaseReaction;
    class Reaction;
    class QueryReaction;

    class DLLEXPORT ReactionAutoLoader
    {
    public:
       ReactionAutoLoader (Scanner &scanner);
       ReactionAutoLoader (const Array<char> &arr);
       ReactionAutoLoader (const char *);

    // reaction_auto_loader.cpp

    #include "reaction/reaction_auto_loader.h"
    ...
    #include "gzip/gzip_scanner.h"
    #include "reaction/reaction.h"
    #include "reaction/query_reaction.h"
    ...
```

## 2.3 Inline Functions

Define functions inline only when they are small, say, **10 lines** or less.

You can declare functions in a way that allows the compiler to expand them inline rather than calling them through the usual function call mechanism.

Inlining a function can generate more efficient object code, as long as the inlined function is small. Feel free to inline accessors and mutators, and other short, performance-critical functions.

# 3 Scoping


## 3.1 Namespaces

With few exceptions, place all code in `indigo` namespace


``` cpp
    #ifndef __molecule_h__
    #define __molecule_h__

    #include "molecule/base_molecule.h"

    namespace indigo {

    class DLLEXPORT Molecule : public BaseMolecule
    ...
```




    