**Note**: This was done on a Mac.

**Step 1: Install Apache Maven**

First, ensure the JAVA_HOME environment variable is set and points to your JDK installation. Go to terminal and type in "echo $JAVA_HOME" which should return the following: /Library/Java/JavaVirtualMachines/jdk1.8.0_45.jdk/Contents/Home

Add the bin directory of the created directory apache-maven-3.3.9 to the PATH environment variable. I opened vim and directly added this to .bash_profile (more info found at http://www.mkyong.com/java/how-to-set-java_home-environment-variable-on-mac-os-x/).

**Step 2: Install Scala**

Download Scala at http://www.scala-lang.org/download/ and add it to PATH

**Step 3: Install ND4J**

Clone ND4J from GitHub:

    git clone https://github.com/deeplearning4j/nd4j.git

Add the following dependency to your pom.xml file:

    <dependency>
        <groupId>org.nd4j</groupId>
        <artifactId>nd4j-x86</artifactId>
        <version>${nd4j.version}</version>
    </dependency>

Then, since nd4j.version is a variable that needs to be set, set it in properties by adding this line of code:

    <nd4j.version>0.4-rc3.8</nd4j.version>

Note that you could select any version you wanted - the one above is just an example.

Compile your pom.xml file.

Finally, run the following test:

    mvn test

Or test backends individually:

    mvn test -pl nd4j-XXXX

1. nd4j-java
1. nd4j-jblas
1. nd4j-jcublas-parent/nd4j-jcublas-X.X
1. nd4j-netlib-blas
1. nd4j-x86

**Step 4: Install ND4S**

I chose to clone from GitHub with the following command:

    git clone https://github.com/deeplearning4j/nd4s.git

Then, I compiled and referenced it:

    cd nd4s
    sbt +publish-local

Finally, I tested that it worked with the following command and created some sample arrays to test that everything was working.

    sbt test:console

**Step 5: Install SBT**

Download SBT from their website at http://www.scala-sbt.org/download.html and use Homebrew (which I used), Macports, or follow the manual installation instructions.