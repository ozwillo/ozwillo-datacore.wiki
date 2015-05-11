The current page gives details about how to set up your development environment.

## System dependencies
In short :

* **Required** : [MongoDB 2.6](http://docs.mongodb.org/manual/installation/), Oracle's [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), [Maven 3](https://maven.apache.org/docs/3.3.1/release-notes.html), [git](http://help.github.com/set-up-git-redirect), openssh _(for git)_

In details : see below.

### [MongoDB 2.6(.9)](http://docs.mongodb.org/manual/installation/)
See [[MongoDB Quickstart]]

### [Java 8(.0_45)](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
sur ubuntu 14 32bits (WARNING rather 64 bits outside development environment) :
as in https://gist.github.com/P7h/9741922

    /usr/bin/wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u45-b14/jdk-8u45-linux-i586.tar.gz
    su
    tar xfz jdk-8u45-linux-i586.tar.gz -C /usr/lib/jvm
    update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.8.0_45/bin/java 2000
    update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk1.8.0_45/bin/javac 2000
    update-alternatives --install /usr/bin/javaws javaws /usr/lib/jvm/jdk1.8.0_45/bin/javaws 2000

NB. Java HotSpot(TM) Server VM warning: ignoring option MaxPermSize=128m; support was removed in 8.0
=> replaced by Metaspace which is unlimited http://stackoverflow.com/questions/18339707/permgen-elimination-in-jdk-8

### [Eclipse (4.4.2 - luna)] (http://eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr2)
To download see : http://eclipse.org/downloads/packages/eclipse-ide-java-developers/lunasr2

To configure the Maven Project:

In Eclipse through "Window > Preferences" and then "Maven > update project". 
In bin/eclipse44oasis (chmod +x ).

A fix for Eclipse44 on ubuntu 14 (see http://www.kaibader.de/fix-eclipse-luna-display-on-ubuntu-14-04/):

    export SWT_GTK3=0
    export UBUNTU_MENUPROXY=0

### [Maven 3](https://maven.apache.org/docs/3.3.1/release-notes.html)
(requires Java)

Get and install the [latest Maven 3.0.x](TODO http://maven.apache.org/docs/3.0.5/release-notes.html). For instance on Linux :

    wget http://apache.crihan.fr/dist/maven/maven-3/3.0.5/binaries/apache-maven-3.0.5-bin.tar.gz -O /tmp/apache-maven-3.0.5-bin.tar.gz
    tar xfz TODO /tmp/apache-maven-3.0.5-bin.tar.gz ~/.

including setup of its environment variables : MAVEN_HOME, PATH but also MAVEN_OPTS (to increase memory, which is required ; or to setup debugging). For instance on Linux, edit your ~/.bashrc :

    # go to repertory before /dev, then set the MAVEN_HOME var-env as next
    export MAVEN_HOME=~/dev/apache-maven-3.0.5
    export PATH=$MAVEN_HOME/bin:$PATH
    # NB. this is useless on Java 8 since no more PermGen space
    export MAVEN_OPTS="-XX:MaxPermSize=128m $MAVEN_OPTS"
    #export MAVEN_OPTS="-Xmx512m $MAVEN_OPTS"
    #export MAVEN_OPTS="-Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,address=8002,server=y,suspend=n"

If running it from Eclipse, configure it in Eclipse as an "external installation" of Maven.

Tested on maven 3.3.1, OLD 3.0.4 & 3.0.5.

### Git
In order to learn how to set up Git, see: http://help.github.com/set-up-git-redirect

If you don't have one, you need to generate your ssh identity (see https://help.github.com/articles/generating-ssh-keys/).

Linux : 

    ssh-keygen -t rsa -C "your_email@example.com"  

Windows (in the cygwin shell):

    ssh-user-config  

And copy the generated .ssh/ files to your home, and there in ssh/ because eclipse needs it, see 
http://www.slideshare.net/loianeg/using-the-egit-eclipse-plugin-with-git-hub-2578587

Then copy the public key contents to your online github profiles' SSH keys, as described at https://help.github.com/articles/generating-ssh-keys .

More at http://inside.mines.edu/~gmurray/HowTo/sshNotes.html

* **See also [Git quickstart](https://github.com/easysoa/EasySOA/wiki/Git-Quickstart)**


## FAQ

### Allow hot code replacement in Tomcat
(for seemless debug & patch from remote debugger)

add reloadable="true" to the root Context XML element of conf/context.xml . BUT don't do this in production, as said at http://tomcat.10.x6.nabble.com/How-to-hot-swap-classes-td2140613.html .

### Fast build
To build without downloading artifacts nor executing tests, do :
    mvn clean install -o -Dmaven.test.skip=true

### Get all sources
In Eclipse, in Windows > Preferences > Maven, check "Download Artifact sources".

Or using Maven command line :
    mvn dependency:sources

### Launch a single test
    mvn -Dtest=*MyClassName install

### Debug tests
Add ```-Xdebug -Xnoagent -Djava.compiler=NONE -Xrunjdwp:transport=dt_socket,address=8002,server=y,suspend=y``` in the MAVEN_OPTS environment variable (```export MAVEN_OPTS="..."``` in command line shell or in your $HOME/.bashrc )

### Debug forked tests
In the surefire plugin conf, set forkMode to "always". To debug forked tests, add ```-Dmaven.surefire.debug="-Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=y,address=8002 -Xnoagent"``` to the mvn command line.

### Maven OutOfMemory errors (not for now)
Increase maven's memory limits (Heap and / or PermGen space)

* by adding ```-Xmx512m -XX:MaxPermSize=128m``` either in your mvn.sh/.bat or in the MAVEN_OPTS environment variable (```export MAVEN_OPTS="..."``` in command line shell or in your $HOME/.bashrc )
* or if in Eclipse (especially with an external installation of maven) in Run configuration > JRE parameters


## Continuous integration
It uses Open Wide's CI platform, which is only available internally.

### Jenkins
As always in Jenkins, start by copying an existing, recent sonar job
* maven 3, Java 7
* for tests, install MongoDB on CI server (see [[MongoDB Quickstart]])

### Code coverage using Sonar and cobertura

The goal is to make the "code coverage" sonar stat go beyond 0%.

#### Code coverage - maven
Create a "sonar" profile and add the cobertura maven plugin to its build.
default conf is OK :

          <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>cobertura-maven-plugin</artifactId>
            <version>2.6</version>
          </plugin>

**BEWARE** additional configuration (configuration : check, execution : clean in clean phase, instrument in process-classes phase) may lead to error when executed in Jenkins sonar post-build action :
NoClassDefFoundError: net/sourceforge/cobertura/coveragedata/TouchCollector

optionally, it may be added to the reporting element :

      <reporting>
        <plugins>
          <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>cobertura-maven-plugin</artifactId>
            <version>2.6</version>
            <configuration>
              <formats>
                <format>html</format>
                <format>xml</format>
              </formats>
            </configuration>
            <reportSets>
              <reportSet>
                <reports>
                  <report>report-only</report>
                </reports>
              </reportSet>
            </reportSets>
          </plugin>
        </plugins>
      </reporting>

#### Code coverage - Jenkins
start by copying an existing, recent sonar job

check that it has a "sonar" post-build action with its sonar-specific maven execution :
* WITH COBERTURA plugin enabled (i.e. its profile enabled etc.), else there will be no coverage
* tests have to be run
* (with enough memory etc.)

On the opposite, tests are useless in the "main" maven build (but with cobertura ??) so they can be disabled there.

#### Code coverage - Sonar
=> OK 59% !


------
## OBSOLETE

### Java 7
Get [JDK 7 from Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html), unpack and install it, setup the JAVA_HOME environment variable to target it (on Linux, in ~/.bashrc or on Ubuntu & Debian using alternatives).

Or from command line only : on Debian Wheezy do

    # Oracle java 7 install (64 bits for Linux), see
    # https://d.stavrovski.net/blog/installing-oracle-java7-on-debian-wheezy/
    # http://blog.mbentley.net/2013/08/installing-oracle-java-7-jre-jdk-on-debian-wheezy/
    wget --no-cookies \
    --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com" \
    "http://download.oracle.com/otn-pub/java/jdk/7/jdk-7-linux-x64.tar.gz" \
    -O /tmp/jdk-7-linux-x64.tar.gz --no-check-certificate
    mkdir /usr/lib/jvm
    tar xfz /tmp/jdk-7-linux-x64.tar.gz -C /usr/lib/jvm
    # lists alternative priorities (if any ex. 1066, make sure the priority number at the end of the following commands is higher ex. 1067)
    update-alternatives --display java
    update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.7.0/bin/java 2000
    update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk1.7.0/bin/javac 2000
    update-alternatives --install /usr/bin/javaws javaws /usr/lib/jvm/jdk1.7.0/bin/javaws 2000
    # to verify or configure alternatives
    #update-alternatives --config java
    # test
    java -version