**Note**: This was done on a Mac.

**Step 1: Install Apache Maven**

First, ensure the JAVA_HOME environment variable is set and points to your JDK installation. Go to terminal and type in "echo $JAVA_HOME" which should return the following: /Library/Java/JavaVirtualMachines/jdk1.8.0_45.jdk/Contents/Home

Add the bin directory of the created directory apache-maven-3.3.9 to the PATH environment variable. I opened vim and directly added this to .bash_profile (more info found at http://www.mkyong.com/java/how-to-set-java_home-environment-variable-on-mac-os-x/).

**Step 2: Install ND4J**

Make sure that you have version 7 or above of Java installed. You can check with the command "java -version"

Install IntelliJ (recommended), unless you want to use Netbeans or Eclipse.

Clone ND4J from GitHub. Then, you should be able to open the directory in IntelliJ.