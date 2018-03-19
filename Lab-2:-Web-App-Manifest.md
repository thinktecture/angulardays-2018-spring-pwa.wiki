# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

In order to be detected by search engines, your app needs a `manifest.json`. If you want to qualify for an app banner, you have to [meet some requirements](https://developers.google.com/web/fundamentals/engage-and-retain/app-install-banners/).

- [ ] Create a new `manifest.json` file in the `src` directory and assign the required properties for an app install banner to be shown (see hint below).
- [ ] Extend `.angular-cli.json` to include this file (add a new entry to the `assets` array below `favicon.ico`).
- [ ] Add an image of your choice (192×192 pixels in size) to the project (you can find a suitable image in the assets folder).
- [ ] Reference the manifest in your `index.html` (refer to the [documentation found in Mozilla’s Development Network](https://developer.mozilla.org/en-US/docs/Web/Manifest)).
- [ ] Cancel and re-run `npm run start-prod`.
- [ ] Open DevTools and navigate to _Application > Manifest_. Check if all properties are set properly.

```json
{
  "short_name": "",
  "name": "",
  "icons": [
    {
      "src": "",
      "sizes": "",
      "type": ""
    }
  ],
  "theme_color": "",
  "start_url": "",
  "display": ""
}
```

# 3. Run on Your Device
To access your application on your Android or iOS 11.3+ device, you can use [ngrok](https://ngrok.com/download), an easy-to-use tunneling tool for exposing localhost ports via public URLs. ngrok is available for free - however, when using the free version we have to deal with some limitations, e.g.:

* Each and every time you start ngrok for a tunnel it will generate new public URLs for you

OK - so now, open one more terminal, navigate to the folder where you downloaded the ngrok executable (or put it into your `PATH`) and run:

**macOS/Linux**

```
$ ./ngrok http 4200 --host-header=localhost --region=eu #for the API
```

**Windows**

```
ngrok http 4200 --host-header=localhost --region=eu
```

The tool will establish a tunnel to your local servers and makes them available using a public hostname, via HTTP and HTTPS.
Note: always use the **HTTPS URLs**!