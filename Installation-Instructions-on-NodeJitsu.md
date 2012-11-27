CrowdGauge runs on [Node.js](http://nodejs.org/) and can be hosted on any server running Node. These instructions are for hosting on [Nodejitsu.com](http://nodejitsu.com/).

# Jitsu setup
1. Install Node.js (this will automatically install the package manager called NPM)
1. Set up an account on [Nodejitsu.com](http://nodejitsu.com/) and follow the instructions in the email. Note: for some reason they include the Ubuntu-specific 'sudo' command in the instructions. If you're not on Ubuntu (or similar) just leave that first part off and run "npm install jitsu -g".
1. As per the email instructions, you will be asked to confirm your account and set up a password.

# Clone crowdgauge from github
1. Clone the github repository: https://github.com/placematters-decision-lab/crowdgauge.git
1. Rename server/config.js.example to server/config.js
1. By default, your application will be run from a subdomain on Nodejitsu (e.g. crowdgauge.jit.su). Open package.json in the root of the repository you just cloned and edit the 'subdomain' property from 'crowdgauge' to whatever you want as your unique URL on jit.su (jitsu will warn you later if its taken). 

# Deploy your application
1. Navigate a command window / terminal to the root of the crowdgauge folder you just cloned (where package.json resides).
1. Run the command: jitsu deploy
1. The application should upload and run, but it will probably return an error at this point because we still need to configure databases.

# Database setup
1. Log in to the [Nodejitsu control panel](https://webops.nodejitsu.com/). 


# Notes
For the testing phase of crowdgauge (as per the instructions above) the application has not been packaged using NPM. Future versions will be installed as a module using NPM and these instructions are likely to change at that point.
