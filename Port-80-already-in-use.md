A program is already using port 80, you either need to disable this or change the port it is using.

If you are not aware of a program using port 80 you can find out easily enough:

OSX: Enter the following (without the quotes) in the terminal "sudo lsof -i -P" and look to see in the output what is using port 80 

Windows: Use the netstat tool in the windows command prompt to let you know which application is already using port 80.

NB we have had one report of a program hogging port 80 but not showing up using the above because it did not open ports per se, instead it was capturing traffic on port 80 for development testing (a standard user is unlikely to come across this).