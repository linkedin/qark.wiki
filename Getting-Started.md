# Quick start
If you're impatient, simply download QARK, then run python qark.py from a computer using Python 2.x.

# Getting started
We have tried our best to make QARK as simple to use as possible. In case you're having any issues, the following walkthrough should resolve any questions you have.

First and foremost, the only prerequisite is having Python 2.x installed, which we will not cover here.

Once you have the raw source, simply type python </path/to/qark/>qark.py and you should be on your way.

During the first run, you will be prompted to agree to the Android SDK license, which is needed for building the exploit APK. If you already have the SDK installed, you will be given the opportunity to specify where it is located.

If you'd like to run QARK in scriptable mode, you can view the options available by using the -h option.

***

## Scriptable mode
For example:
 python ~/Documents/qark/qark.py -h
```
 usage: qark.py [-h] [-s int] [-m MANIFEST] [-p APKPATH]
                [-a AUTODETECT | -c CODEPATH] [-e EXPLOIT] [-d DEBUGLEVEL] [-v]
                [-r REPORTDIR] [-t ACCEPTTERMS | -b BASESDK]

 QARK - Andr{o}id Source Code Analyzer and Exploitation Tool

 optional arguments:
   -h, --help            show this help message and exit

 Required:
   -t ACCEPTTERMS, --acceptterms ACCEPTTERMS
                         Automatically accept terms and conditions when
                         downloading Android SDK
   -b BASESDK, --basesdk BASESDK
                         Specify the full path to the root directory of the
                         Android SDK

 Mode:
   -s int, --source int  1 if you have an APK, 2 if you want to specify the
                         source selectively

 When --source=2:
   -m MANIFEST, --manifest MANIFEST
                         Enter the full path to the manifest file. Required
                         only when --source==2
   -a AUTODETECT, --autodetectcodepath AUTODETECT
                         AutoDetect java source code path based of the path
                         provided for manifest. 1=autodetect, 0=specify
                         manually
   -c CODEPATH, --codepath CODEPATH
                         Enter the full path to the root folder containing java
                         source. Required only when --source==2

 When --source=1:
   -p APKPATH, --pathtoapk APKPATH
                         Enter the full path to the APK file. Required only
                         when --source==1

 Optional:
   -e EXPLOIT, --exploit EXPLOIT
                         1 To generate ADB commands for exploitation, 2 To
                         generate a targeted exploit APK
   -d DEBUGLEVEL, --debug DEBUGLEVEL
                         Debug Level. 10=Debug, 20=INFO, 30=Warning, 40=Error
   -v, --version         Print version info
   -r REPORTDIR, --reportdir REPORTDIR
                         Specify full path for output report directory.
                         Defaults to /report
```
## Interactive mode
If you prefer to use QARK in interactive mode, you'll initially be presented with two options:
```                                                
INFO - Initializing...
INFO - Identified Android SDK installation from a previous run.
INFO - Initializing QARK


Do you want to examine:
[1] APK
[2] Existing Java source code
```
Choose option 1) to examine a pre-built (non-obfuscated APK) or option 2) to examine an Android project (no spaces in the paths please). QARK will work best if all the imported classes are included in the path specified for the project, otherwise it will log when it reaches a dead end.

# APK decompiling
If you chose option 1 above, QARK will attempt to return the APK to it's original Java, but unfortunately, this process is imperfect, due to limitations of the decompilers. To somewhat counteract the decompiler flaws, we make multiple decompilers attempt the process simultaneously and merge the results, to provide the best results possible.

Once the files are decompiled, the process under the hood is the same as if you started from source.

If you chose the APK option, you will next be presented with options to either specify a path (no spaces in the path please) or pull the APK directly from a device. Before choosing option 2), ensure your device is connected, with debugging enabled and that you have configured it to permanently trust the computer you're running QARK from. Once ready, choose option 2) and press Enter. QARK will present a list of all APKs it found on your device in a numbered menu format. Simply locate the number that corresponds with the APK you want to test, enter the number and press Enter.

# Viewing the Attack Surface
Once the APK has been examined, you should see and option to view the AndroidManifest.xml. This is simply provided for convenience, to allow manual inspect, all found issues will be reported on the next screen.

# Static Code Analysis
After the AndroidManifest.xml file is parsed, the decompilers run. QARK will show status bars for each of the decompilers. If you one is stalled for too long, or you're just too impatient, you can press C to continue as-is, but we recommend allowing time for at least 2 of the decompilers to finish. Once QARK finishes decompiling, it will show statistics on how many files were corrupted and how many were recovered. Press Enter to continue.

At this point, QARK will automatically parse all the Java files which are directly exposed via configurations in the AndroidManifest.xml file. It is looking for ways a malicious application could communicate with yours to either extract information, injection malicious payloads or invoke sensitive APIs to abuse your apps' functionality.

Next, QARK will run several modules specifically designed to perform several specific vulnerability checks.

# Vulnerability Modules
Included in these are:
* Reviewing all WebView configurations for potential issues
* Searching for all Broadcast Intents sent
* Looking for Activities which return data via the setResult
* Looking for X.509 certificate validation errors
* Looking for implicit Intents used when creating Pending Intents
* Looking for TapJacking preventions (coming soon, but currently manually testable via the exploit APK)
* Any issues which arise from supporting older version of the Android OS
* Explicit or implicit use of ECB mode in Cipher.getInstance
* Use of Weak RNG (coming soon)
* Use of a fixed seed with SecureRandom (coming soon)
* Inclusion of cryptographic private keys in the source
* Instances of PreferenceActivity which are exported
* Any files with the MODE_WORLD_READABLE or MODE_WORLD_WRITEABLE options set
* Any uses of Context - checkCallingPermission, rather than enforceCallingPermission (coming soon)
* Locating content providers for manual review
* Locating use of grantUriPermissions which allows access to any Content Provider path

# Exploitation
Once the scanning completes, you will be presented with an exploit menu to attempt verification of found issues, whenever it is possible.
```
For the potential vulnerabilities, do you want to:
[1] View / Execute ADB Exploit Commands
[2] Create a custom APK for exploitation
[3] Exit
Enter your choice:
```

Choosing option 1) will simply display the _adb_ commands necessary to exploit issues, when they are exploitable in this manner. This is simply to verify the findings and possibly useful to share with developers or for better understanding of what is going on under the hood.

Choosing option 2) will start the process of creating an APK specifically designed to exploit the vulnerabilities discovered in the scanning phase. It also embeds some useful tools which can be used either for further exploration or as a general testing tool. See the exploit APK section for more details.

Again, prior to proceeding, if you want to deploy the APK to your device, you should connect it, ensure debugging is enabled and that you have permanently trusted the computer QARK is running on.

When prompted, and you have completed the above, enter Y and press Enter. Press Enter again if everything is setup properly.
```
Do you want to install this to your device? (y/n)

Please remove any previous installations of QARK's exploit APK, ensure your device is connected, unlocked, debugging is enabled and you accepted the connection prompt, then press any key to continue
```
If anything fails with the installation, you should be able to find the exploit APK here: /qark/build/QARK/app/build/outputs/apk/app-debug.apk

# Exploit APK
The exploit APK has several components:

1. File browser - Allows for browsing of the device file system. Currently this does not make use of root permissions, since we're primarily concerned with protecting non-rooted devices. We may expand this capability in the near future.

2. Broadcast Intent Sniffer - Allows for snooping of any unprotected Broadcast Intents sent on the device

3. Intent Sender - This allows for sending of arbitrary Intents. The initial view will be populated with customized Intents, listed by the android:action name from the AndroidManifest.xml file, to test exploiting discovered vulnerabilities. Clicking on one of the listed Intents will display the specifics of the Intent, including the component being attacked, the android:action and fields to enter any Intent Extra values for any of the keys located, where you can enter any desired values. The menu in the upper right-hand corner will open to "Add a new Intent", which allows you to specify all the necessary values including Component Name, Package Name, Intent Action - drop down gives standard actions, Data, Intent Category, Intent Flags and Intent Extras as a Key/Value pair. The plus sign button will allow for entering several Intent Extras. Clicking Next will allow you specify what the Intent is intended to do. Once configured, click SEND INTENT. You may need to observe the behavior of the target application, depending on what is being exploited, to determine what, if any actions are taken as a result of the Intent sent.

4. The Exploit Exported Activities option will list any Activities exported from an application. Clicking any of these will launch the Activity and if any result is returned, it will be displayed in the exploit APK, to aid in looking for any data exfiltration type of vulnerabilities.

5. The Tap Jacking Exploit option will list any exported Activities, which can be launched by another application, since this is generally required for a malicious application to attack yours, as it needs an active UI element available to operate on. Once the Activity is started, you will see a transparent overlay on the application, which allows you to verify the UI elements are still active (tap-able). Note that an attacker would actually be overlaying an opaque screen on top of your application to trick a user into unwittingly operating it, not a transparent one. The tap jacking overlay is timed, so you will see it exit after a brief period. We are considering extending this, but left it as-is for now, since it is annoying to have to kill the app to get back to the exploit APK.

We are currently working on additional modules, so check back here frequently for updated code. This project is under active development, so there are many more fun things to come. We hope you will find it useful and please feel free to contribute back in anyway you can, even if it's just getting the word out about QARK!


