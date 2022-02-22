# GitHub

In order that Observatory can pull from the desired git repository which may be private configuration is always needed.
Observatory will need informations about 3 topics ([Client](https://github.com/FireboltCasters/Observatory/wiki/GitHub#client), [Repository](https://github.com/FireboltCasters/Observatory/wiki/GitHub#repository) & [Location](https://github.com/FireboltCasters/Observatory/wiki/GitHub#location)). Optional you can change the [branch](https://github.com/FireboltCasters/Observatory/wiki/GitHub#branch).All configuration can be done in the ```.env``` file.

## Client

To download the repository or check for updates and read the latest commit Observatory needs client credentials. You will need an access token, like a [personal access token](#Client credentials https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token).

```
GIT_AUTH_USERNAME="user@example.com"
GIT_AUTH_PERSONAL_ACCESS_TOKEN="ghp_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
````


## Repository 

To let Observatory find and check the correct repository you need to provide information who owns the repository and the repository name.
In the following example it is set to facebook's react-native project. You can take the informations from the url ```https://github.com/facebook/react-native``` where you can see the name of the owner and the repository name.

```
GIT_PROJECT_OWNER="facebook"
GIT_PROJECT_REPO="react-native"
```

## Location

In order that Observatory can pull to the correct location on your disk, you need to provide the location of your git repository you wish to update.

If your git repository is also the root of your docker-compose repository, you can set both paths using:
```
FOLDER_PATH_TO_PROJECT="/root/Services/MyReactRepo"
```

Alternatively if your docker-compose differs from your git repository root you must set the following:
```
FOLDER_PATH_TO_GIT_REPO="/root/Services/MyReactRepo"
```


## Branch

If you wish that Observatory looks for a different branch than ```main``` you can set this as well. 

```
GIT_BRANCH="myOtherBranch"
```