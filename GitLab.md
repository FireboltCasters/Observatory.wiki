# GitLab and custom git management systems

Additional to the configurations of the [GitHub](https://github.com/FireboltCasters/Observatory/wiki/GitHub) settings, you need further configuration.

* <YOUR_GITLAB_SERVER> will stand for you desired GitLab Server domain

Currently we only support GitLab API version 4. You can test if you GitLab system is using v4 by calling ```https://<YOUR_GITLAB_SERVER>/api/v4/version```

```console
nano .env
```

```
REPOSITORY_MANAGEMENT="GitLab"
REPOSITORY_MANAGEMENT_BASE_URL="https://<YOUR_GITLAB_SERVER>/"
GIT_AUTH_CREDENTIAL_FIELDNAME_USER="username"
```

