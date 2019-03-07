# Overview
Mallard is a server located in the ADS Lab running Ubuntu

# Access
## Locally
You can login locally at the ADS Lab using your account credentials

## Remotely
You can [ssh](https://en.wikipedia.org/wiki/Secure_Shell) into the server from anywhere with an internet connection

### Linux and OSX
1. Open a terminal and run the following command to connect to the server:
```ssh [username]@mallard.stevens.edu```
2. You will be prompted for your password
3. You will arrive at your home directory

### Windows
1. Using a [terminal emulator](https://en.wikipedia.org/wiki/Terminal_emulator) such as [PuTTY](https://www.putty.org/) connect to the server via SSH
2. You will arrive at your home directory

# Running the project
1. Clone the git repository
2. Change directories to the cloned repo
3. **Currently Stevens IT has only opened port 5000**, so you will need to change the port that the Express server runs on to 5000 in `app.js` if it is not set to 5000 already
4. Access the project from any machine connected to the Stevens network at [http://mallard.stevens.edu:5000/](http://mallard.stevens.edu:5000/)
