### 20200521

* After much work, the server has been rewritten to use Groovy scripted services. To write a service to run on the server, simply create a script in the scripts directory. See the simple example scripts as templates. The rest is up to you.
* See the wiki page on how to to test the server.
* Check out the issues list if you want to contribute.
* Parameters can now be passed to the script via the ScriptResource object. See the google.groovy example to see how parameters can be read.
* There is now an Ant build file in the project root which will clean, compile and build an executable jar.  It will also allow you to run the application from the compiled files or from the generated jar file.  There is also a massive manifest file which needs trimming down in terms of the dependencies, some of which I suspect are not required at runtime.
* The current development branch is jServer2_03_devel. This is also the current default branch.

