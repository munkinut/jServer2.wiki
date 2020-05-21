To test the server: 

1. Make sure you've edited the configs in the config directory
2. Build the server
3. Run the server
4. Make sure there are scripts in the scripts folder
5. Fire up a telnet client (make sure that you switch echo on so you can see what you're typing)

     `telnet localhost 10000`

6. Type the name of a script (the scripts are in the scripts directory) with any arguments you want to pass and press Enter

     `groovyTest hello kitty`

7. The script will hopefully run and output a message back to your telnet session. If it does not, check the log which will be reporting on the console, fix it and report the issue on this site.

