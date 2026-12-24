# packages.osctrl.net

APT repository for [osctrl](https://github.com/jmpsec/osctrl) DEB packages, served at https://packages.osctrl.net with GitHub Pages.

`web/` is the site. Do not edit `web/dists/` or the key files by hand: the `apt` job of osctrl's release workflow updates them on every release, and `.github/workflows/web.yml` deploys `web/` on every push to `main`. The pages (`web/index.html`, `web/rpm/index.html`, `web/arch/index.html`) are edited here; releases only update the key fingerprint in them. `web/assets/` comes from [osctrl.net](https://github.com/jmpsec/osctrl.net), with the code-block fade-in removed from `site.js`. The packages themselves stay assets of each osctrl GitHub release; Cloudflare redirects `/pool/<tag>/<file>` to them. See [deploy/cicd/apt/README.md](https://github.com/jmpsec/osctrl/blob/develop/deploy/cicd/apt/README.md) in osctrl.

## Serve locally

`make serve` serves `web/` with `npx http-server`.
