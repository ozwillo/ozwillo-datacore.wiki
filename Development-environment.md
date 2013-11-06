### MongoDB
See [[MongoDB Quickstart]]

### Java 7
Get [JDK 7 from Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and install it.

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

### FAQ

**To allow hot code replacement in Tomcat** (for seemless debug & patch from remote debugger) :

add reloadable="true" to the root Context XML element of conf/context.xml . BUT don't do this in production, as said at http://tomcat.10.x6.nabble.com/How-to-hot-swap-classes-td2140613.html .