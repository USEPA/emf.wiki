You'll need the Apache Ant executable and the Apache Ivy library.

- Apache Ant https://dlcdn.apache.org//ant/binaries/apache-ant-1.10.15-bin.zip
- Apache Ivy https://dlcdn.apache.org//ant/ivy/2.5.3/apache-ivy-2.5.3-bin.zip

You'll need Java 8 or higher.

```
> java -version
java version "23.0.2" 2025-01-21
```

Clone the EMF repository from GitHub:

```
> git clone https://github.com/USEPA/emf.git
```

Update the property `ivy.default.ivy.user.dir` in the following build.properties files:

- AnalysisEngine/build.properties
- Commons/build.properties
- EMF/build.properties

Set the value to your home directory, e.g.
```
ivy.default.ivy.user.dir=C:/Users/<username>/.ivy2
ivy.default.ivy.user.dir=/Users/<username>/.ivy2
ivy.default.ivy.user.dir=/home/<username>/.ivy2
```

There are various Ant tasks that need to be run in different directories. Switch into the appropriate directory and run the following command with the task name:

```
path/to/bin/ant -f ivy_build.xml -lib path/to/ivy <task>
```

### AnalysisEngine tasks

`> cd AnalysisEngine`

`install_local_cosu`
- This task publishes the local cosu.jar library into your Ivy cache.

`publish`
- This task compiles the AnalysisEngine library and publishes it into your Ivy cache.

### Commons tasks

`> cd Commons`

`publish`
- This task compiles the Commons library (epa-commons.jar) and publishes it into your Ivy cache.

### EMF tasks

`> cd EMF`

`install_local_axis_jar`
- This task publishes the local Axis libraries into your Ivy cache.

`install_local_jgraphx`
- This task publishes the local jgraphx.jar library into your Ivy cache.

`install_local_kmlGenerator`
- This task publishes the local kmlGenerator.jar library into your Ivy cache.

The next set of tasks build the EMF server component, client library, and installer.

`app-dist`
- This task builds the EMF server component and creates the emf.war file in the EMF/build/sandbox directory.

`"client-dist(only jar)"`
- This task builds the EMF client library and creates the emf-client.jar file in the EMF/build/sandbox directory.

`"client-installer(only jar)"`
- This task builds the EMF client installer and creates the emf-client-installer.jar and runinstaller.bat files in the build directory.

`resolve`
- This task creates a directory named "repository" with libraries checked out from the Ivy cache. When running the EMF client, you can point your CLASSPATH to this directory.

