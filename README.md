# pare.ing

The website for Pare, served by GitHub Pages from the root of `main`. Plain HTML and CSS, no build step here.

- `index.html`: the home page.
- `relay/`: how to run a relay. The same instructions as `docs/relay.md` in the app's repository: change both.
- `join/`: turns `https://pare.ing/join#r=<roomId>&k=<roomKey>` into `pare://join?r=…&k=…` and opens the app. The room key stays in the fragment, so it never reaches the server.
- `call/`: Pare in the browser. Built from `web/` in the app's repository and copied here by its `scripts/web.sh`: change it there, not here.
- `CNAME`: the custom domain.

Preview locally with `python3 -m http.server` and open http://localhost:8000.
