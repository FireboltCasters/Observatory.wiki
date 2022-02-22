# GitLab and custom git management systems

Additional to the configurations of the [GitHub](https://github.com/FireboltCasters/Observatory/wiki/GitHub) settings, you need further configuration.

* <YOUR_GITLAB_SERVER> will stand for you desired GitLab Server domain

Currently we only support GitLab API version 4. You can test if you GitLab system is using v4 by calling ```https://<YOUR_GITLAB_SERVER>/api/v4/version```

Different from GitHub you will need your username instead of your email in ```GIT_AUTH_USERNAME```.
You will need a personal access token, which can be found at: https://<YOUR_GITLAB_SERVER>/-/profile/personal_access_tokens


```console
nano .env
```

```
REPOSITORY_MANAGEMENT="GitLab"
REPOSITORY_MANAGEMENT_BASE_URL="https://<YOUR_GITLAB_SERVER>/"

GIT_AUTH_USERNAME=exampleusername

GIT_AUTH_CREDENTIAL_FIELDNAME_USER="username"
```


## No SSL certificate

If you git server has no SSL certificate you can let Observatory ignore it: [Ignore No SSL](https://github.com/FireboltCasters/Observatory/wiki/Variables#git-repositories-with-no-ssl)
