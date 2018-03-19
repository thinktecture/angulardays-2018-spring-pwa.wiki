# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

Add a file called ngsw-manifest.json to the src directory. The extended Webpack build process will pick this file up and merge it with the file generated during your project’s build. The Angular Service Worker can be configured using this file. Set the following content in order to get offline availability working even for the “empty” route and other application routes.

```json
{
  "routing": {
    "index": "/index.html",
    "routes": {
      "/": {
        "prefix": false
      }
    }
  }
}
```