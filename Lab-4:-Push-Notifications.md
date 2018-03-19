# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

For sending push notifications, you need a valid pair of keys for the [_Voluntary Application Server Identification (VAPID) for Web Push_](https://tools.ietf.org/html/draft-ietf-webpush-vapid-04) standard.

- [ ] Go to `https://web-push-codelab.glitch.me/`
- [ ] Copy the public key

Now let’s prepare our Progressive Web App for push notifications. Luckily, the Angular Service Worker already supports this. The `@angular/service-worker` package provides a `SwPush` service which can be used for managing push notification subscriptions. In the constructor of `app.module.ts`, implement the following:

- [ ] Inject an instance of the `SwPush` service
- [ ] Request a subscription from the `SwPush` instance (`requestSubscription({ serverPublicKey: '' })`)
- [ ] Paste the generated VAPID key for `serverPublicKey`
- [ ] Subscribe (either use the `then` method or upgrade the promise to an observable via `fromPromise` and then `subscribe` it) and log the registration to the console (`reg => console.log(reg)`)
- [ ] Re-run `npm run start-prod`

In this scenario, we’ll just log the registration to the DevTools console. In production scenarios, you would send the information to your backend or a third-party service. Using the information from the console, you can now send push notifications to your application or device.