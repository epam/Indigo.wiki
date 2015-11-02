Table of Contents
=================

  * [1 Overview](#1-overview)
  * [2 Header Files](#2-header-files)
    * [2.1 The #define Guard](#21-the-define-guard)
    * [2.2 Forward Declarations](#22-forward-declarations)
    * [2.3 Inline Functions](#23-inline-functions)
  * [3 Scoping](#3-scoping)
    * [3.1 Namespaces](#31-namespaces)
  * [4 Classes](#4-classes)
    * [4.1 Non-copyable by default](#41-non-copyable-by-default)
    * [4.2 Delegating and Inheriting Constructors](#42-delegating-and-inheriting-constructors)
    * [4.3 Structs vs. Classes](#43-structs-vs-classes)
    * [4.4 Inheritance](#44-inheritance)
    * [4.5 Operator Overloading](#45-operator-overloading)
  * [5 Functions](#5-functions)
    * [5.1 Parameter Ordering](#51-parameter-ordering)
    * [5.2 Write Short Functions](#52-write-short-functions)
  * [6 Indigo specific components](#6-indigo-specific-components)
  * [7 C++11 features](#7-c11-features)
    * [7.1 auto](#71-auto)
    * [7.2 Iterators](#72-iterators)
  * [8 Naming](#8-naming)
    * [8.1 File Names](#81-file-names)
    * [8.2 Type Names](#82-type-names)
    * [8.3 Variable Names](#83-variable-names)
    * [8.4 Class Data Members](#84-class-data-members)
    * [8.5 Struct Data Members](#85-struct-data-members)
    * [8.6 Global Variables](#86-global-variables)
    * [8.7 Constant Names](#87-constant-names)
    * [8.8 Function Names](#88-function-names)
    * [8.9 Macro Names](#89-macro-names)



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


# 4 Classes

Classes are the fundamental unit of code in Indigo. Every object or function should be part of a class

## 4.1 Non-copyable by default

By default all classes should be **non-copyable**. It decreases a huge amount of errors.  If you want to make you structure copyable, it should be a simple structure (only simple type fields) and `struct` must be used instead of `class`. You can use the basic class `NonCopyable` to inherit. For example:

``` cpp
    #include "base_cpp/non_copyable.h"

    ...
    class DLLEXPORT Graph : public NonCopyable
    {
    ...
``` 

## 4.2 Delegating and Inheriting Constructors

Use delegating and inheriting constructors when they reduce code duplication.

Delegating and inheriting constructors are two different features, both introduced in C++11, for reducing code duplication in constructors. Delegating constructors allow one of a class's constructors to forward work to one of the class's other constructors, using a special variant of the initialization list syntax. For example:

``` cpp
    X::X(const string& name) : name_(name) {
      ...
    }

    X::X() : X("") {}
```

Use delegating and inheriting constructors when they reduce boilerplate and improve readability. Be cautious about inheriting constructors when your derived class has new member variables. Inheriting constructors may still be appropriate in that case if you can use in-class member initialization for the derived class's member variables.
    

## 4.3 Structs vs. Classes

Use a struct only for passive objects that carry data; everything else is a class.


## 4.4 Inheritance

**Composition** is often more appropriate than inheritance. When using inheritance, make it public.

When a sub-class inherits from a base class, it includes the definitions of all the data and operations that the parent base class defines. In practice, inheritance is used in two major ways in C++: implementation inheritance, in which actual code is inherited by the child, and interface inheritance, in which only method names are inherited.

All inheritance should be public. If you want to do private inheritance, you should be including an instance of the base class as a member instead.

Make your destructor virtual if necessary. If your class has virtual methods, its destructor should be virtual.

## 4.5 Operator Overloading

Overload operators judiciously. Do not create user-defined literals.

Define overloaded operators **only if** their meaning is obvious, unsurprising, and consistent with the corresponding built-in operators. For example, use | as a bitwise- or logical-or, not as a shell-style pipe.


# 5 Functions

## 5.1 Parameter Ordering

When defining a function, parameter order is: inputs, then outputs.

## 5.2 Write Short Functions

Prefer small and focused functions.

We recognize that long functions are sometimes appropriate, so no hard limit is placed on functions length. If a function exceeds about 40 lines, think about whether it can be broken up without harming the structure of the program.

# 6 Indigo specific components

# 7 C++11 features

## 7.1 auto

Use auto to avoid type names that are just clutter. Continue to use manifest type declarations when it helps readability, and never use auto for anything but local variables.


In C++11, a variable whose type is given as auto will be given a type that matches that of the expression used to initialize it. You can use auto either to initialize a variable by copying, or to bind a reference.

``` cpp
    vector<string> v;
    ...
    auto s1 = v[0];  // Makes a copy of v[0].
    const auto& s2 = v[0];  // s2 is a reference to v[0].
```

## 7.2 Iterators

User iterators and create an iterable types for your classes if needed. Iterate vertices example:

``` cpp
    for (auto i : graph.vertices()) {
        const Vertex &v = graph.getVertex(i);
        ...
```


# 8 Naming

## 8.1 File Names

Filenames should be all lowercase and can include underscores (_) or dashes (-). Follow the convention that your project uses. If there is no consistent local pattern to follow, prefer "_".

Examples of acceptable file names:

    my_useful_class.cc
    my-useful-class.cc
    myusefulclass.cc
    myusefulclass_test.cc // _unittest and _regtest are deprecated.


## 8.2 Type Names

Type names start with a capital letter and have a capital letter for each new word, with no underscores: MyExcitingClass, MyExcitingEnum.

The names of all types — classes, structs, typedefs, enums, and type template parameters — have the same naming convention. Type names should start with a capital letter and have a capital letter for each new word. No underscores. For example:

``` cpp
    // classes and structs
    class UrlTable { ...
    class UrlTableTester { ...
    struct UrlTableProperties { ...

    // typedefs
    typedef hash_map<UrlTableProperties *, string> PropertiesMap;

    // enums
    enum UrlTableErrors { ...
```

## 8.3 Variable Names

The names of variables and data members are all lowercase, with underscores between words. Data members of classes (but not structs) additionally have leading underscores. For instance: a_local_variable, a_struct_data_member, _a_class_data_member.
Common Variable names

For example:

``` cpp
    string table_name;  // OK - uses underscore.
    string tablename;   // OK - all lowercase.

    string tableName;   // Bad - mixed case.
```

## 8.4 Class Data Members

Data members of classes, both static and non-static, are named like ordinary nonmember variables, but with a trailing underscore.

``` cpp
    class TableInfo {
      ...
     private:
      string table_name_;  // OK - underscore at end.
      string tablename_;   // OK.
      static Pool<TableInfo>* pool_;  // OK.
    };
```

## 8.5 Struct Data Members

Data members of structs, both static and non-static, are named like ordinary nonmember variables. They do not have the trailing underscores that data members in classes have.

``` cpp
    struct UrlTableProperties {
      string name;
      int num_entries;
      static Pool<UrlTableProperties>* pool;
    };
```


## 8.6 Global Variables

There are no special requirements for global variables, which should be rare in any case, but if you use one, consider prefixing it with g_ or some other marker to easily distinguish it from local variables.


## 8.7 Constant Names

Variables declared constexpr or const, and whose value is fixed for the duration of the program, are named `UPPER_CASE`. For example:

``` cpp
    const int DAYS_IN_WEEK = 7;
```


All such variables with static storage duration (i.e. statics and globals, see Storage Duration for details) should be named this way. 

## 8.8 Function Names

Regular public functions should be named `lowerCamelCase`. Private function should be leading underscored. 

``` cpp
    class MyClass {
       public:
       ...
       bool isEmpty() const { return _num_entries == 0; }
 
       private:
       int _num_entries;
       void _calculateEntries();
    };

```

## 8.9 Macro Names

Macros should be named `UPPER_UNDESCORED`

``` cpp
    #define ROUND(x) ...
    #define PI_ROUNDED 3.0
```





