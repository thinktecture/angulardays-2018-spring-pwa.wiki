# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

In order to be detected by search engines, your app needs a `manifest.json`. If you want to qualify for an app banner, you have to [meet some requirements](https://developers.google.com/web/fundamentals/engage-and-retain/app-install-banners/).

Create a new `manifest.json` and assign the required properties for an app install banner to be shown. You may also refer to the [documentation found in Mozilla’s Development Network](https://developer.mozilla.org/en-US/docs/Web/Manifest). Add an image of your choice (192×192 pixels in size) to the project (you can find a suitable image in the assets folder). Don’t forget to reference the manifest in your `index.html`.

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

**Note:** Files found in the `src/assets` folder will be copied automatically to the destination folder. For the `manifest.json`, you have to extend `.angular-cli.json` to include this file (add a new entry to the `assets` array below `favicon.ico`).

<details>
<summary><strong>Optional</strong></summary>

Run `ng serve --prod` and test your app using the Lighthouse Chrome extension. Access your app on your Android tablet or phone and try to add it to the home screen.

</details>