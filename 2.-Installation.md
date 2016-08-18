#Installation

1. Install Scala: 2.10.x (http://www.scala-lang.org/download/) Be sure to add scala/bin folder to your environment.
2. Install Maven 2.0x+ at https://maven.apache.org/download.cgi and be sure to add Maven to your environment.
3. Install Spark 1.6.0 which has a Scala 2.10 dependency at http://spark.apache.org/downloads.html. To build for Scala 2.10, run the following commands from your Spark folder:

    ```
    ./dev/change-scala-version.sh 2.10
    mvn -Pyarn -Phadoop-2.4 -Dscala-2.10 -DskipTests clean package
    ```

4. Add the installation folder to your environment SPARK_HOME = /path/to/installation
5. Download the latest version of SciSpark from https://github.com/SciSpark/SciSpark
6. SBT: v0.13.5+ http://www.scala-sbt.org/download.html
7. Within your SciSpark folder, run ```sbt clean assembly```
8. Find where your SciSpark.jar (or similarly named) file is and get its path as follows /path_to_SciSpark/target/scala-2.10/SciSpark.jar.
9. Download and untar Zeppelin 0.5.6 at https://zeppelin.incubator.apache.org/download.html
10. Find zeppelin-env.sh.template in Zeppelin's conf folder and create zeppelin-env.sh with the following command:

    ```
    cp zeppelin-env.sh.template
    ```

11. Point your configuration to your SciSpark jar file by adding the following to zeppelin-env.sh:

    ```
    export ZEPPELIN_JAVA_OPTS="-Dspark.jars=/path/to/SciSpark.jar"
    export SPARK_SUBMIT_OPTIONS="--jars /path/to/SciSpark.jar"
    ```

12. Start Zeppelin:

    ```
    bin/zeppelin-daemon.sh start
    ```

13. Open your local configuration (localhost:8080/#) and create a new note. Paste the following into the first cell:

    ```
    //SciSpark imports
    import org.dia.Parsers
    import org.dia.core.{ SciSparkContext, SciTensor }
    import org.dia.algorithms.mcc.MCCOps
    import org.dia.algorithms.mcc.MainDistGraphMCC
    import org.dia.urlgenerators.{RandomDatesGenerator}
    ```

14. Run this note. If it works, your configuration is set up correctly.
15. Now, we want to change the skin of our notebook to have a SciSpark theme. This can be done by downloading a zip file of the Zeppelin web repo at https://github.com/SciSpark/scispark_zeppelin_web. Then, go to your zeppelin installation and replace all folders under webapps/webapp/ with the folders of the same name under your web installation's src folder.

Possible pitfalls:

Your computer may cache some of your web files, resulting in a page that does not display the SciSpark skin correctly. If you suspect this is the case, you can reset the cache with command + shift + R (on Mac).

