# blog.hale.ngo redirects

The Hale blog moved from `blog.hale.ngo` to [hale.ngo/blog](https://hale.ngo/blog/). This repository is what `blog.hale.ngo` serves now: one small page per old address that sends it to the same page in its new place.

GitHub Pages has no server-side redirects, so each page redirects from the browser: a script that keeps the query and the fragment, a `<meta http-equiv="refresh">` for when scripts are off, and a `<link rel="canonical">` naming the new address, which is what tells a search engine the page moved. `404.html` sends any other path to the same path under `hale.ngo/blog`.

The pages cover every address the blog had when it moved in November 2026. `feed.xml` is a last feed with one item that names the new feed, for readers still subscribed to the old address.

Nothing here is built. A page added to the blog after the move never had an address here and needs no entry.

## GitHub Pages

In Settings, Pages: deploy from the `main` branch, folder `/`, custom domain `blog.hale.ngo` (the `CNAME` file), "Enforce HTTPS" on once the certificate is issued. In DNS, `blog` stays a `CNAME` record on hale.ngo pointing to `hale-mtu.github.io`. `.nojekyll` keeps Pages from running Jekyll over the files.

## License

Licensed under the [`GNU Affero General Public License v3.0 or later`](LICENSE).
