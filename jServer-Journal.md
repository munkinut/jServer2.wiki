### 20200523

* I have learned a little bit of JMX and have converted the jServer application into a JMX managed app. It is now started and stopped via the jConsole application that comes with Java. I will give instructions on how to compile, run and manage the application soon. It's not perfect but it's a start.
* Been thinking about how to stop the server without calling System.exit(0). Maybe some kind of semaphore that causes threads to expire and not restart. Maybe there's an easier way.  The join() method in threads works well in some test applications I've written, but I could only get it to work when the class implements Runnable rather than extends Thread. In jServer2, all of the threads extend the Thread class. I might convert them to Runnable.
* **Update**: No need to convert them to Runnable. I managed to get join() working. I also was able to start and stop the application repeatedly inside the MBean server using jconsole, and once that was working, I decided to incorporate a forced quit, which attempts to stop() then does a System.exit(0). This also kills the MBean server on which the MXBean is hosted. Once this has happened, you can't use the jconsole to manage the application. The answer is to restart the MBean server then restart the jconsole, then start the application from there.
* **Update**: There are now instructions on how to build, run and test jServer2. See the HOW TO pages of this wiki.

### 20200522

* I looked into methods of controlling the server (start, stop and restart) and JMX is a likely candidate. For now though, I've instituted a gross, dirty hack with a script that forces a System.exit(0).
* Have looked at new thread tools, techniques etc and am considering changing synchronized boolean running for something more modern. Semaphores and Locks are possibilities, as are Executors as I understand it so far.
* There is now a multi-threaded test client that fires commands at the server. It shows that ScriptService is running single-threaded and really needs to be multi-threading.
* **Update:** I replaced synchronized booleans with AtomicBoolean which is a threadsafe alternative. The ScriptService running single-threaded was not an issue.  The ListenerThread is multi-threaded and has a reference to ScriptService.

### 20200521

* After much work, the server has been rewritten to use Groovy scripted services. To write a service to run on the server, simply create a script in the scripts directory. See the simple example scripts as templates. The rest is up to you.
* See the wiki page on how to to test the server.
* Check out the issues list if you want to contribute.
* Parameters can now be passed to the script via the ScriptResource object. See the google.groovy example to see how parameters can be read.
* There is now an Ant build file in the project root which will clean, compile and build an executable jar.  It will also allow you to run the application from the compiled files or from the generated jar file.  There is also a massive manifest file which needs trimming down in terms of the dependencies, some of which I suspect are not required at runtime.
* The current development branch is jServer2_03_devel. This is also the current default branch.

