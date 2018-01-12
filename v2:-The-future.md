# Why is v2 necessary?
Non-standard development practices hinder the proper usage and expansion of QARK as a tool. Some of the pain points include: 
* not supporting Python 3
* low unit test coverage
* spaghetti code
* globals/code smell

These issues hinder our maintenance and slow the pace of innovation in detecting new issues. 

# Goal
There are multiple goals for QARK's v2.

1. Create Python 2.7 and Python 3.x compatible code base
1. Unit test coverage in excess of 70%
1. Conform to naming standards for methods, variable names and modules
1. Untangle spaghetti code improve abstractions
1. Retain the important functionality QARK had before v2

Overall, these goals should help improve the code quality and stability.

# Mission
Users should be able to easily scan an APK from their phone/computer, Java code from their computer and see what vulnerabilities it contains which would be available in different standard formats (HTML, XML, JSON, terminal output). Optionally, the user can install an APK that generates exploits for vulnerabilities on their device.

# Design of Functionality
Overall structure of the v2 will be as follows:
![QARK Diagram](https://raw.githubusercontent.com/linkedin/qark/v2/docs/qark_diagram.png)


Where QARK is the main command line file. Each box represents a logical class or type. Direct access should be followed. For instance, QARK cannot directly access the vulnerabilities found without going to the Scanner, Reporter, or APKBuilder objects.

# Functionality by Importance
In order to provide deliverables throughout the process, we will write code by order of importance to the application. This ensures that the essential pieces of the application are completed at the earliest timeframe as a deliverable. All code should be ran through front-end command line parsing and as Python importable modules.

Order of importance is as follows:

1. APK decompilation to source code
1. Baseline security checks to run on source code
1. Terminal and HTML output
1. Exploitable APK generation
1. Plugin/extensibility framework, extra security checks
1. JSON/XML outputs

# Methodology
Test-driven development where applicable and include Sphinx/rST docstrings in all modules and functions. Development on the QARK v2 will happen on the public GitHub repo under a new branch. When the branch is complete we will make it the new master branch and continue support.

Development will be tracked by the GitHub project. Once a ticket is completed, the next in order should be assigned and worked on.