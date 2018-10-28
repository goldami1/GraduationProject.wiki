Deploy Phase
============
* Images and resources should be placed in root dir and composed only from small letters and underlines. Furthermore, all resources should be marked as AndroidResource for being compiled into the APK file.
* On deploy for Android, there's an entirely annoying environmental-independent error - "ResolveLibraryProjectImports" task failed unexpectedly error. To solve the problem - you should clean the solution. Than, build all solution's projects from top to buttom, each one at a time.

Programming Phase
=================
* Server-side certificate for secured communication. (SSL) - There's an issue w/ Xamarin.Forms framework which prevent to work insecurely. (Although there was a try to override and atrophy the validation method (make the validating method to always return true) - there was no success w/ it)
* TabbedPage template - framework fault
* Plugins and features that use reflection cause impossible use of xamarin live player. However, the debugger can be used instead.
* Although a rebuild is done - Xamarin.Forms sometimes use the old code for the rebuilding process. to fix this matter - remove obj and bin folders, and proceed once again with the rebuilding process.
* Internal properties aren't bindable. however, public once are indeed bindable.
* Following upgrade of XF version to >= 2.5 - a listview custom renderer began partially working (continued to a change that been made in caching strategy of xamarin's listview code)
* Slave NavigationPage management
* Custom Renderers

UI Design Phase
===============

Code Design Phase
=================
* Multythreaded (UI and Logics) consideration
* MVVM
