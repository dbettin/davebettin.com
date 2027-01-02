# davebettin.com

Dave Bettin's one-page about site: a typed memo on graph paper, set in Space Mono with a little teal. It is rendered on the server and served by one small binary.

## Run it

You need [Blood](https://github.com/anomalyco/blood) 0.0.25 or later and Clang.

```sh
blood pkg fetch
blood build about_site.main -o about-site
./about-site 8000 --assets about_site/static
```

Then open http://localhost:8000.

## Where things are

- `about_site/site.blood`: the page, including the bio, projects and links.
- `about_site/static/`: the stylesheet, the Space Mono font (OFL) and the icons. `static/icons/SOURCES.txt` lists where each icon comes from.
- `vendor/plasma/`: the parts of the plasma web toolkit the site uses.

## Hosting

The site runs on an [exe.dev](https://exe.dev) VM as a systemd service on port 8000, which exe.dev serves over HTTPS.

Pushing to `master` deploys it. Every minute a timer on the VM checks this repo, and when `master` has moved it builds the new commit and swaps it in. Before building, it writes the commit's date into `about_site/updated.blood`, so the memo's "updated" line always shows when the site last changed. If the new build doesn't answer, the VM puts the previous one back. A deploy takes about a minute, and `journalctl -u davebettin-deploy` on the VM shows how it went.

## License

[MIT](LICENSE). The Space Mono font is under the SIL Open Font License (`about_site/static/fonts/OFL-space-mono.txt`), and the icons keep the licenses listed in `about_site/static/icons/SOURCES.txt`.
