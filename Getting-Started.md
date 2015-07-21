## Where to start
We have tried our best to make QARK as simple to use as possible. In case you're having any issues, the following walkthrough should resolve any questions you have.

First and foremost, the only prerequisite is having Python 2.x installed, which we will not cover here.

Once you have the raw source, simply type python </path/to/qark/>qark.py and you should be on your way.

During the first run, you will be prompted to agree to the Android SDK license, which is needed for building the exploit APK. If you already have the SDK installed, you will be given the opportunity to specify where it is located.

If you'd like to run QARK in scriptable mode, you can view the options available by using the -h option.

### Scriptable mode
For example:
python ~/Documents/qark/qark.py -h

  ______           ___      .______       __  ___ 
 /  __  \         /   \     |   _  \     |  |/  / 
|  |  |  |       /  ^  \    |  |_)  |    |  '  /  
|  |  |  |      /  /_\  \   |      /     |    <   
|  `--'  '--.  /  _____  \  |  |\  \----.|  .  \  
 \_____\_____\/__/     \__\ | _| `._____||__|\__\ 
                                                  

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

### Interactive mode
If you prefer to use QARK in interactive mode, you'll initially be presented with two options:

  ______           ___      .______       __  ___ 
 /  __  \         /   \     |   _  \     |  |/  / 
|  |  |  |       /  ^  \    |  |_)  |    |  '  /  
|  |  |  |      /  /_\  \   |      /     |    <   
|  `--'  '--.  /  _____  \  |  |\  \----.|  .  \  
 \_____\_____\/__/     \__\ | _| `._____||__|\__\ 
                                                  

INFO - Initializing...
INFO - Identified Android SDK installation from a previous run.
INFO - Initializing QARK


Do you want to examine:
[1] APK
[2] Existing Java source code

Choose option 1) to examine a pre-built (non-obfuscated APK) or option 2) to examine an Android project (no spaces in the paths please). QARK will work best if all the imported classes are included in the path specified for the project, otherwise it will log when it reaches a dead end.

## APK decompiling
If you chose option 1 above, QARK will attempt to return the APK to it's original Java, but unfortunately, this process is imperfect, due to limitations of the decompilers. To somewhat counteract the decompiler flaws, we make multiple decompilers attempt the process simultaneously and merge the results, to provide the best results possible.

Once the files are decompiled, the process under the hood is the same as if you started from source.

If you chose the APK option, you will next be presented with options to either specify a path (no spaces in the path please) or pull the APK directly from a device. Before choosing option 2), ensure your device is connected, with debugging enabled and that you have configured it to permanently trust the computer you're running QARK from. Once ready, choose option 2) and press Enter. QARK will present a list of all APKs it found on your device in a numbered menu format. Simply locate the number that corresponds with the APK you want to test, enter the number and press Enter.

### Viewing the Attack Surface
Once the APK has been examined, you should see and option to view the AndroidManifest.xml. This is simply provided for convenience, to allow manual inspect, all found issues will be reported on the next screen.

###Static Code Analysis
After the AndroidManifest.xml file is parsed, the decompilers run. QARK will show status bars for each of the decompilers. If you one is stalled for too long, or you're just too impatient, you can press C to continue as-is, but we recommend allowing time for at least 2 of the decompilers to finish. Once QARK finishes decompiling, it will show statistics on how many files were corrupted and how many were recovered. Press Enter to continue.

At this point, QARK will automatically parse all the Java files which are directly exposed via configurations in the AndroidManifest.xml file. It is looking for ways a malicious application could communicate with yours to either extract information, injection malicious payloads or invoke sensitive APIs to abuse your apps' functionality.

Next, QARK will run several modules specifically designed to perform several specific vulnerability checks.

###Vulnerability Modules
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






