### Login via Persona reports "audience mismatch: domain mismatch"
This is probably because you have chosen to use a custom domain or <your_subdomain>.nodejitsu.com rather than <your_subdomain>.jit.su. The 'appURL' property that gets used by Persona is specified in the config.js file. By default this property uses the SUBDOMAIN environment variable that is automatically set by NodeJitsu and appends ".jit.su"

### You get connection errors when trying to connect to Redis.
If you've elected to use a Redis provider other than Iris, you will need to make sure that you have set the correct environment variables for host and port. The default Redis port is 9859 but the setup instructions specify 6379 for Iris.