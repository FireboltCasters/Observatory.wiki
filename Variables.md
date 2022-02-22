All variables can be found here: [docker-github-reloader EnvHelper](https://github.com/FireboltCasters/docker-github-reloader/blob/master/src/ignoreCoverage/EnvHelper.ts)

## Set and add variables

More variables can be found in the other sections, depending on the topic.

By setting or adding variables in ```docker-compose.yaml``` you can add new variables just like with the ```.env``` file.

* LOG_LEVEL: (0-5) 0: DEBUG, 1: INFO, 2: WARN, 3: ERROR
* REPOSITORY_MANAGEMENT_BASE_URL: default: "https://api.github.com"
* GIT_AUTH_CREDENTIAL_FIELDNAME_USER: default: "username"
* GIT_BRANCH: default: "main"
* FOLDER_PATH_TO_GIT_REPO: default: ${FOLDER_PATH_TO_PROJECT}
* FOLDER_PATH_TO_DOCKER_PROJECT: default: ${FOLDER_PATH_TO_PROJECT}

## Git Repositories with no SSL

If your git management system has no or an incorrect SSL certificate you can let Observatory ignore this by setting:

```
CUSTOM_COMMAND_PRE_COMMANDS="export GIT_SSL_NO_VERIFY=true"
```