CrowdGauge runs on [Node.js](http://nodejs.org/) and can be hosted on any server running Node. These instructions are for hosting on [Nodejitsu.com](http://nodejitsu.com/).

# Jitsu setup
1. Install Node.js (this will automatically install the package manager called NPM)
1. Set up an account on [Nodejitsu.com](http://nodejitsu.com/) and follow the instructions in the email. Note: for some reason they include the Ubuntu-specific 'sudo' command in the instructions. If you're not on Ubuntu (or similar) just leave that first part off and run "npm install jitsu -g".
1. As per the email instructions, you will be asked to confirm your account and set up a password.

# Clone crowdgauge from github
1. Clone the github repository: https://github.com/placematters-decision-lab/crowdgauge.git
1. Open package.json and edit the 'subdomain' property from 'crowdgauge' to whatever you want as your unique URL on Nodejitsu (e.g. crowdgauge.jit.su) (jitsu will let you know whether its taken as 'crowdgauge' is). 

# Deploy your application
1. Navigate a command window / terminal to the root of the crowdgauge folder you just cloned (where package.json resides).
1. Run the command: jitsu deploy

# Database setup
1. Log in to the [Nodejitsu control panel](https://webops.nodejitsu.com/). 
