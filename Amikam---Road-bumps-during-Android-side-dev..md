Deploy Phase
============
* Images and resources should be placed in root dir and composed only from small letters and underlines. Furthermore, all resources should be marked as AndroidResource for being compiled into the APK file.
* On deploy for Android, there's an entirely annoying environmental-independent error - "ResolveLibraryProjectImports" task failed unexpectedly error. To solve the problem - you should clean the solution. Than, build all solution's projects from top to buttom, each one at a time.

Programming Phase
=================
* TabbedPage template - framework fault
* Plugins - Reflection fault

UI Design Phase
===============

Code Design Phase
=================
* Multythreaded (UI and Logics) consideration
* MVVM
