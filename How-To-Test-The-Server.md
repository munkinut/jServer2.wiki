1. Make sure you've edited the configs in the config directory
2. Build the server - See **How To Build The Server**
3. Run the server - See **How To Build The Server**
4. Make sure there are scripts in the scripts folder
5. Fire up a telnet client (the Windows telnet client is rubbish. Use puTTY, and be sure to configure it to use RAW data rather than telnet) and connect to localhost port 12321 or whatever you have this set to in the config.
6. Once you connect to the server, you will get a greeting. Type the name of a script (the scripts are in the scripts directory) with any arguments you want to pass and press Enter. For example:

     `groovyTest hello kitty`

7. The script will hopefully run and output a message back to your telnet session. If it does not, check the log which will be reporting on the console, fix it if you can and report the issue on this site. If there is no log output, edit the jserver.logging.properties file in the config directory and restart the server (See **How To Build The Server**)
8. Compile and run the test client which you'll find in the the test directory of the source tree.
