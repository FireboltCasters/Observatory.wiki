# GitLab of University of Osnabrück

In the .env file:

```
REPOSITORY_MANAGEMENT="GitLab"
REPOSITORY_MANAGEMENT_BASE_URL="https://vm862.rz.uos.de/" # GitLab Server
GIT_AUTH_CREDENTIAL_FIELDNAME_USER="username"
CUSTOM_COMMAND_PRE_COMMANDS="export GIT_SSL_NO_VERIFY=true" # Ignore ssl certificate
```

If the server is behind a proxy

```
HTTP_PROXY="http://www-proxy.rz.uni-osnabrueck.de:80"
HTTPS_PROXY="http://www-proxy.rz.uni-osnabrueck.de:80"
NO_PROXY="127.0.0.1,localhost"
```