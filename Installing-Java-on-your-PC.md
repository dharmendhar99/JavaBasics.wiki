Installation of Java on your PC.

Step 1.
1. Goto Java SE download [Java SE](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. Under "Java Platform, Standard Edition" ⇒ "Java SE 10.0.{x}", where {x} denotes a fast running update number ⇒ Click the JDK's "Download" button.
3. Under "Java SE Development Kit 10.0.{x}" ⇒ Check "Accept License Agreement".
4. Choose the JDK for your operating system, i.e., "Windows" (for 64-bit Windows OS), and download the installer (e.g., 
   "jdk-10.0.{x}_windows-x64_bin.exe" - 390MB).

Step 2.
Run the downloaded installer (e.g., "jdk-10.0.{x}_windows-x64_bin.exe"), which installs both the JDK and JRE.
By default:
  JDK is installed in directory "C:\Program Files\Java\jdk-10.0.{x}", where {x} denotes the upgrade number; and
  JRE is installed in "C:\Program Files\Java\jre-10.0.{x}".
Accept the defaults and follow the screen instructions to install JDK and JRE.

Step 3:
Include JDK's "bin" Directory in the PATH
Windows' Shell searches the current directory and the directories listed in the PATH environment variable (system variable) for executable programs. JDK's programs (such as Java compiler javac.exe and Java runtime java.exe) reside in the sub-directory "bin" of the JDK installed directory. You need to include "bin" in the PATH to run the JDK programs.

To edit the PATH environment variable in Windows 7/8/10:

Launch "Control Panel" ⇒ (Optional) System and Security ⇒ System ⇒ Click "Advanced system settings" on the left pane.
Switch to "Advanced" tab ⇒ Push "Environment Variables" button.
Under "System Variables" (the bottom pane), scroll down to select "Path" ⇒ Click "Edit...".
For Windows 10 (newer releases):
You shall see a TABLE listing all the existing PATH entries (if not, goto next step). Click "New" ⇒ Enter the JDK's "bin" directory "c:\Program Files\Java\jdk-10.0.{x}\bin" (Replace {x} with your installation number!!!) ⇒ Select "Move Up" to move this entry all the way to the TOP.

Step 4: Verify the JDK Installation
Launch a CMD shell via one of the following means:

Click "Search" button ⇒ Enter "cmd" ⇒ Choose "Command Prompt", or
right-click "Start" button ⇒ run... ⇒ enter "cmd", or
(Prior to Windows 10) click "Start" button ⇒ All Programs ⇒ Accessories (or Windows System) ⇒ Command Prompt, or
(Windows 10) click "Start" button ⇒ Windows System ⇒ Command Prompt.
Issue the following commands to verify your JDK installation:

Issue "path" command to list the contents of the PATH environment variable. Check to make sure that your <JAVA_HOME>\bin is listed in the PATH.
Don't type prompt>, which denotes the command prompt!!! Key in the command (highlighted) only.
// Display the PATH entries
prompt> path
PATH=c:\Program Files\Java\jdk-10.0.{x}\bin;[other entries...]
Issue the following commands to verify that JDK/JRE are properly installed and display their version:
// Display the JRE version
prompt> java -version
java version "10.0.{x}" 2018-04-17
Java(TM) SE Runtime Environment 18.3 (build 10.0.1+10)
Java HotSpot(TM) 64-Bit Server VM 18.3 (build 10.0.1+10, mixed mode)

// Display the JDK version
prompt> javac -version
javac 10.0.{x}

Step 5:
Many Java applications (such as Tomcat) require the environment variable JAVA_HOME to be set to the JDK installed directory.

To set the JAVA_HOME environment variable:

First, find your JDK installed directory. For JDK 10, the default is "c:\Program Files\Java\jdk-10.0.xx", where xx is the upgrade number. Use your "File Explorer" to view this directory and take note of your JDK installed directory.
Check if JAVA_HOME is already set. Start a CMD and issue:
SET JAVA_HOME
If you get a message "Environment variable JAVA_HOME not defined", proceed to the next step. 
If you get "JAVA_HOME=C:\Program Files\Java\jdk-10.0.{x}", verify that it is set correctly to your JDK directory. If not, proceed to the next step.
To set the environment variable JAVA_HOME in Windows 10/8/7: Launch "Control Panel" ⇒ (Optional) System and Security ⇒ System ⇒ Advanced system settings ⇒ Switch to "Advanced" tab ⇒ Environment Variables ⇒ System Variables (the bottom pane) ⇒ "New" (or look for "JAVA_HOME" and "Edit" if it is already set) ⇒ In "Variable Name", enter "JAVA_HOME" ⇒ In "Variable Value", enter your JDK installed directory you noted in Step 1. (In the latest Windows 10: you can push the "Browse Directory..." button and select the JDK installed directory to avoid typo error.)
To verify, RE-START a CMD (restart needed to refresh the environment) and issue:
SET JAVA_HOME
JAVA_HOME=c:\Program Files\Java\jdk-10.0.{x}   <== Verify that this is YOUR JDK installed directory
Notes: Windows' environment variables (such as JAVA_HOME, PATH) are NOT case-sensitive.

