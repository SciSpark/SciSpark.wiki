**Note**: This was done on a Mac.

**Step 1: Install Apache Maven**

First, ensure the JAVA_HOME environment variable is set and points to your JDK installation. Go to terminal and type in "echo $JAVA_HOME" which should return the following: /Library/Java/JavaVirtualMachines/jdk1.8.0_45.jdk/Contents/Home

Add the bin directory of the created directory apache-maven-3.3.9 to the PATH environment variable. I opened vim and directly added this to .bash_profile (more info found at http://www.mkyong.com/java/how-to-set-java_home-environment-variable-on-mac-os-x/).

**Step 2: Install Scala**

Download Scala at http://www.scala-lang.org/download/ and add it to PATH

**Step 3: Install ND4J**

Clone ND4J from GitHub:

    git clone https://github.com/deeplearning4j/nd4j.git

Compile ND4J with the following commands:

    cd nd4j
    mvn clean install -DskipTests -Dmaven.javadoc.skip=true

Add (and compile) the following dependency to your pom.xml file:

    <dependency>
        <groupId>org.nd4j</groupId>
        <artifactId>nd4j-x86</artifactId>
        <version>${nd4j.version}</version>
    </dependency>