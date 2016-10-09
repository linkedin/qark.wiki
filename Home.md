Welcome to the QARK wiki!

QARK (Quick Android Review Kit) is a framework for auditing and exploiting (for vulnerability proof of concept purposes) Android applications. It's designed to be flexible and extensible, for use either by developers, as part of the SDLC and/or security personnel and has the ability to perform static code analysis on source code or already built APKs. It can be run in interactive or scriptable mode. 

When run on an application, QARK will produce an HTML report highlighting any discovered vulnerabilities and possible security issues. Additionally, when possible, it will create either ADB commands to verify a vulnerability, or optionally, build an APK customized to attempt vulnerability verification for any discovered issues.

It has been designed to operate on code you own or have been granted access to, for testing, so it makes no attempts to deal with obfuscated code. Please consult your local laws as to whether code reversing/decompiling/disassembling is legal in your area and do not use this tool if it violates any applicable laws.

As an added bonus, QARK will provide you with some valuable tools, that are useful regardless of which app you scan. You will find a File Browser, TapJacking tester, configurable Intent sender and Broadcast Intent sniffer. To access these, simply scan any app and install the exploit APK on your device.

Ultimately, we are endeavoring to educate developers and security auditors on Android application security. Whenever possible, we will provide robust descriptions of issues and their remediations, along with links to authoritative resources where you can learn more about the issues.

If you're an Android application security enthusiast, would like to alert us to a vulnerability we could test for, or a developer who thinks they can improve our code, please contact us as to how you can contribute to making QARK better.

Currently QARK only supports OSX/*nix (Windows support planned) and the sole requirement is Python 2.x, as we attempted to handle the rest for you.

Running QARK as a build step in Jenkins requires increasing the memory allocated to the JVM.
Change the value of JAVA_ARGS="-Xmx<mem_size>m" in /etc/default/jenkins to a value greater than 1024 (4096 works well, smaller may work).

Please review the LICENSE and README files for additional details on copyrights, etc. Certain portions of the QARK application contain code which is currently being patented, so please consult a project owner (Anthony Trummer, Tushar Dalvi and/or LinkedIn, Inc.) prior to re-using any of the custom code or concepts.






