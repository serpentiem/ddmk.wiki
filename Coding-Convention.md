# General

* Use camelCase for variables and PascalCase for functions.
* Prefer tabs over spaces.
* Put curly braces that define a scope on the next line.
* Avoid external libraries, especially the C++ standard library.
* Avoid classes.
* Avoid namespaces.
* If you have to show that a variable or function belongs to something, prepend that something's name and an underscore.

For example:
~~~
// Before
bool enable = false;

// After
bool System_Actor_enable = false;
~~~
* Try to anticipate your variables' ranges and use the appropriate datatypes. Oftentimes this allows for nifty optimizations.
* Prefer `//` over `/**/` for comments and add a space after `//`.

# Includes

* Keep the following order and leave an empty line between categories.
~~~
Core

3rd Party

Root

System

Game

Cosmetics

Other

Variable typedefs

Variables

Function typedefs

Functions
~~~
* List `#includes` alphanumerically. If there's a valid reason to do otherwise add a short comment explaining why this is necessary.