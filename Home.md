Welcome to the Final Year Project wiki!
---
Important remarks collected during project implementation time frame
====================================================================
* to be able to use the visual studio IDE for ios development, I need a virtual machine (VMware) that would run the Mac OS.
The VM running MacOS provides a platform for ios app deployment.
The deployment itself, coding and debugging happens through windows-visual-studio. For it's needed to define the MacOS VM as an agent (in visual studio)

* To be able to install MacOS on VMware, there's a need of the following patching software:
https://github.com/DrDonk/unlocker

* There are two options of having an app project development using Xamarin.
"Xamarin Native", "Xamarin Forms".
In Xamarin Forms, GUI development based on XML code.
_**IMPORTANT:**_ In case of need to implement a GUI module that is impossible to be done (the way we want) using the XML - only then it's possible to developer the module (render) in the native platform language.

* There must be a wide use of "dependency injection" design pattern

**Innovi API Proxy - Notes**

* We have found that the best libraries to use for API calls while developing using Xamarin are Json.net and HttpClient.
attempting to use different tools such as System.Json and HttpWebRequest/HttpWebResponse resulted in various exceptions / Compiler errors due to incompatibility issues with Xamarin

* SSL certificate issue: If the API does not have an official SSL certificate an exception is thrown while sending the http request due to security issues. Attempting to bypass this error by changing the Handler from ServicePointManager.ServerCertificateValidationCallback results in an exception in Xamarin project but works in .Net core projects. We have not been able to discover the reason for this so far.
For this reason it is essential for the API to have an official certificate to avoid this problem.
---