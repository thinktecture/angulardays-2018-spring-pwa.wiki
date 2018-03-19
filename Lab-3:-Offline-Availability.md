# 1. Update repository

On your command line, perform the following steps:

```bash
$ git reset --hard
$ git pull
```

# 2. Lab

Our service worker is active now. Run `ng serve --prod`, navigate to [http://localhost:4200](http://localhost:4200) and open the Google Chrome Developer Tools (F12 or ⌘⌥I). Investigate the options in _Applications > Service Worker_. Tick the “Offline” checkbox and reload the page (maybe twice). Does it work as intended?