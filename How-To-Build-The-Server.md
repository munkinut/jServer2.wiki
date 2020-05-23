* There is now an ant script to help you build, test and run the server.

* You will need to download and reference dependent jars. These are Groovy 3 and Apache Commons (I will soon put together a list of the commons packages that you need). The full list of library jars is in the manifest.mf file in the project root. I am sure that the list has many jars on it that are not needed, but finding out what is needed is difficult at best so I reference all of the Groovy 3.0.3 libs and the Apache commons libs required for Configuration2.


    To build:

        `ant clean`
        `ant dist`

    To run the JMX MBean Server:

        `ant run`


* When running the JMX MBean Server, ant will block waiting for the run task to end.  It will print "Waiting..." to the shell console. jServer is now ready to be managed by jconsole.  In a new shell window:


        `jconsole`


* The jconsole application (which sits in the <JAVA_HOME>\bin directory) starts up.

* In the connections window, you will see the MBean Server, called "net.munki.jServer.Main". Select it and click "Connect".

* You will get a dialog about SSL not being available, click on "Insecure Connection".

* jconsole will then start up the Instrumentation window, showing an overview of the stats for the server.

* Click on the MBeans tab.  It will show a list of MBeans including "net.munki.jServer".

* Open the "net.munki.jServer" tree node, and then open the "Operations" tree node.

* You will see "**start()**, **stop()** and **quit()**" listed as possible operations.  Click on the **start()** tree node, then in the right-hand pane click the "**start()**" button.

* You can check if the server is running by checking the status of the "running" attribute (Attributes are next to Operations in the tree structure).

* To test that the server is really running and waiting for commands, read and follow the instructions in the "**How To Test The Server**" page of the wiki.

* Once you have tested the server.  Here is an explanation of what the other MBean operations do:

**stop()** - stops jServer but leaves it under the control of the MBean Server, and therefore still controllable via jconsole.

**quit()** - stops jServer, but also exits from the MBean Server, and is therefore no longer controllable via jconsole. If you do this, jconsole will report that the connection to the server has been lost. Click OK and wait for jconsole to recover.

* Close the jconsole connection session and if desired, start a new one (having restarted the MBean server from ant).

* Thats it!

* Alternatively, the project is an IntelliJ IDEA project, so you can build and run it from there.


