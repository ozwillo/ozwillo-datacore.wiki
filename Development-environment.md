* MongoDB : see [[MongoDB Quickstart]]

### FAQ

**To allow hot code replacement in Tomcat** (for seemless debug & patch from remote debugger) :

add reloadable="true" to the root Context XML element of conf/context.xml . BUT don't do this in production, as said at http://tomcat.10.x6.nabble.com/How-to-hot-swap-classes-td2140613.html .