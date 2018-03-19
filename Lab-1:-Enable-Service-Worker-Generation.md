# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

Next, we want to enable service worker generation and have a look at the differences before and after. Hence, run `ng build --prod` on your command line and check the build outputs in the dist folder relative to your project’s directory. The contents of the dist folder will be replaced on every new build, so make sure to either copy the directory listing or make a screenshot of the folder contents.

Now enable service worker generation by running this command: `ng set apps.0.serviceWorker true`

As a result, the `serviceWorker` property of the first entry in your `.angular-cli.json` will be set to `true`. Now run `ng build --prod` again and compare the results.

Note: You would usually start a new service worker-enabled project by running `ng new <project> --service-worker` on your command line. This automatically sets up the service worker for you.