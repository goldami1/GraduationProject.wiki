Recommended Libraries
=====================

* We have found that the best libraries to use for API calls while developing using Xamarin are Json.net and HttpClient.
Attempting to use different tools such as System.Json and HttpWebRequest/HttpWebResponse resulted in various exceptions / Compiler errors due to incompatibility issues with Xamarin

SSL Certificate
=====================
* SSL certificate issue: If the API does not have an official SSL certificate an exception is thrown while sending the http request due to security issues. Attempting to bypass this error by changing the Handler from ServicePointManager.ServerCertificateValidationCallback results in an exception in Xamarin project but works in .Net core projects. We have not been able to discover the reason for this so far.
For this reason it is essential for the API to have an official certificate to avoid this problem.

Working Offline
===============
* It is recommended to create a dummy proxy project which emulates the true proxy's functionality to allow for development while the API is down.
---