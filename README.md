# linux-pharo.github.io

This repository publishes the documentation site of
[linux-pharo](https://github.com/linux-pharo/linux-pharo) at
<https://linux-pharo.github.io/>. It holds no pages and no build output,
only the workflow that publishes.

To change a page, edit `README.md` or `docs/` in
[linux-pharo/linux-pharo](https://github.com/linux-pharo/linux-pharo). How
the site is built is described in
[`site/README.md`](https://github.com/linux-pharo/linux-pharo/blob/main/site/README.md)
there.

## How the site is published

[`.github/workflows/pages.yml`](.github/workflows/pages.yml) checks out
linux-pharo/linux-pharo, builds `site/`, checks the internal links of the
result and deploys it to GitHub Pages. A build with a broken link is not
deployed; the site stays as it was.

The workflow runs when it is started and, as a fallback, every six hours:

```sh
gh workflow run pages.yml -R linux-pharo/linux-pharo.github.io
gh workflow run pages.yml -R linux-pharo/linux-pharo.github.io -f ref=<branch, tag or commit>
```

The first form publishes `main` of linux-pharo/linux-pharo.

It exists as a repository of its own because GitHub serves a site at the
root of `linux-pharo.github.io` only from a repository of that name. The
site was first served under `/linux-pharo/`; those addresses forward to the
new ones.

## License

MIT, like linux-pharo/linux-pharo; see its
[LICENSE](https://github.com/linux-pharo/linux-pharo/blob/main/LICENSE).

linux-pharo is an independent project. It is not affiliated with, sponsored
by or endorsed by Linus Torvalds, the Linux Foundation, the Pharo Consortium
or the Pharo project.
