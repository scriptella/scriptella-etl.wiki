# Build
Type `ant` to build scriptella.jar

Type `ant test` to run jUnit tests, you may need to add jUnit to Ant's classpath.

Sometimes you may get JVM crashes during unit testing, like
    EXCEPTION_ACCESS_VIOLATION (0xc0000005) at pc= 
    This bug is caused by a default client JVM, as a workaround use -server JVM ,e.g. -Xmx256m -Xms64m - XX:MaxPermSize=128m -server 


# Releasing
1. Checkout into a separate folder
1. Create `custom.build.properties` in the root folder and update as appropriate. `dtddoc.dir`/`forrest.dir` required to be set. (Both forrest and DTDDoc can be downloaded from Scriptella's Google Drive [scriptella-forrest-dependencies.zip](https://drive.google.com/file/d/1Wjc02bveBfLfaswh7vAgFvI7IY4RB6qD/view?usp=sharing).)

1. Type `ant dist` to produce source/binary artifacts
1. Type `ant -f build-docs.xml site` to generate site
1. Type `ant -f build-docs.xml site_postprocess` to apply customization to site, like stats, ads etc.

TODO: Use maven release plugin.

# Forrest/docs
## Install
Follow [Installing Forrest](https://forrest.apache.org/docs_0_90/your-project.html#intro)

Add env variables:
```
    export FORREST_HOME=/full/path/to/forrest
      
    PATH=$PATH:$FORREST_HOME/bin
```
Install DTDDoc. 

**Note:**
Both forrest and DTDDoc can be downloaded from Scriptella's Google Drive [scriptella-forrest-dependencies.zip](https://drive.google.com/file/d/1Wjc02bveBfLfaswh7vAgFvI7IY4RB6qD/view?usp=sharing).
Forrest was combined from [2 tar files](http://forrest.apache.org/mirrors.cgi) - sources and dependencies.

## Use
