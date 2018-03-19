# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

Now let’s prepare our Progressive Web App for push notifications. Luckily, the Angular Service Worker already supports this. To enable push notifications, extend the ngsw-manifest.json as follows:

```json
"push": {
  "showNotifications": true,
  "backgroundOnly": false
},
```

The exact steps required to add support for push notifications depend on the runtime platform. In order to use push messaging in Chrome, you will have to create a Google Cloud Messaging API key. Use Android App as a platform and enter an arbitrary namespace. Note down the sender ID and the server API key. In your manifest.json, add a new property and enter your sender ID there:

```json
{
  // ...
  "gcm_sender_id": "<Sender ID>"
}
````

Next, we have to subscribe for push notifications. This can be done by injecting a reference of the Angular Service Worker into the constructor of the AppModule:

```ts
constructor(serviceWorker: NgServiceWorker) {
  serviceWorker.registerForPush()
    .subscribe(registration => console.log(JSON.stringify(registration)));
}
```

In this scenario, we’ll just log the registration to the console. In production scenarios, you would send the information to your backend or a third-party service. Using the information from the console, you can now send push notifications to your application or device.