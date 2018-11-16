# **Deploy Phase**
In the meantime, I'm using free provisioning to deploy the Xamarin.iOS application to the iOS device without being part of any Apple Developer Program.
The Provisioning Profiles created in this way will expire after one week (untill 05/05/2018).

# **ERROR: Xamarin.iOS project: CS1703: Multiple assemblies with equivalent identity have been imported**
I've got a problem after updating the Visual Studio 2017 to new version. The solution is being built by Visual Studio 2017. The Forms and Android projects build fine. However, the iOS fails to build, with the following error:

1>CSC : error CS1703: Multiple assemblies with equivalent identity have been imported: 'C:\Users\newuser.nuget\packages\system.reflection.emit\4.3.0\ref\netstandard1.1\System.Reflection.Emit.dll' and 'C:\Program Files (x86)\Microsoft Visual Studio\Preview\Enterprise\Common7\IDE\ReferenceAssemblies\Microsoft\Framework\Xamarin.iOS\v1.0\Facades\System.Reflection.Emit.dll'. Remove one of the duplicate references.

After spending hours trying to resolve this myself, and looking for a solution in the Internet, I may have found a solution. Although it does feel wrong, it has got me past the issue.

Moving / Deleting the Xamarin.iOS version of System.Reflection.Emit.dll from the directory on Mac: /Library/Frameworks/Xamarin.iOS.framework/Versions/Current/lib/mono/Xamarin.iOS/Facades

After doing that, it has solved the build problem for me and enebled me to deploy and run the app on a device.

# **A Problem to display video in the Xamarin.iOS project**
Still does not work

# Can't deploy iOS project to the iphone, after updating it to iOS 12.1
get this error:
/Users/gilronen/Documents/GitHub/GraduationProject/AgentVI/AgentVI.iOS/MTOUCH: Error MT0091: This version of Xamarin.iOS requires the iOS 12.1 SDK (shipped with Xcode 10.1). Either upgrade Xcode to get the required header files or set the managed linker behaviour to Link Framework SDKs Only (to try to avoid the new APIs). (MT0091) (AgentVI.iOS).

solution: to update xcode on the MAC OS to 10.1 version