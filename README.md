# pare.ing

The website for Pare, served by GitHub Pages from the root of `main`. Plain HTML and CSS, no build step.

- `index.html`: the home page.
- `join/`: turns `https://pare.ing/join#r=<roomId>&k=<roomKey>` into `pare://join?r=…&k=…` and opens the app. The room key stays in the fragment, so it never reaches the server.
- `CNAME`: the custom domain.

Preview locally with `python3 -m http.server` and open http://localhost:8000.
