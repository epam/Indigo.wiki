# Overview 
General guide for writing C++ code for Indigo toolkit 
This guide is based on and takes most of approaches from [Google C++ guide](https://google.github.io/styleguide/cppguide.html)


# Header Files
## The #define Guard

All header files should have #define guards to prevent multiple inclusion. The format of the symbol name should be <PROJECT>_<PATH>_<FILE>_H_.

To guarantee uniqueness, they should be based on full name of header and **underscores**. For example, the file molecule/molecule_cool_component.h in should have the following guard:

```
   #ifndef __molecule_cool_component_h__
   #define __molecule_cool_component_h__
   ...
   #endif  // __molecule_cool_component_h__