# tylerbenster.com

Edit the master branch only; GitHub Actions will build and push to Site, which is then hosted.

# Post-run
Once, by hand, must run `sudo certbot --nginx -d www.tylerbenster.com`

## Building
Requires GHC 9.10 + cabal (`brew install ghcup && ghcup install ghc 9.10.3 --set && ghcup install cabal recommended --set`) and Node 20+.

```
npm install
npm run css:watch                # Tailwind v4 -> static/master.css
cabal run site -- watch          # http://127.0.0.1:8000
```

Production build: `npm run css && cabal run site -- build` (output in `_site/`).

Haskell deps are pinned via `index-state` in `cabal.project`; to upgrade, `cabal update`, bump the timestamp, and rebuild.
Tailwind config lives in `static/css/entry.css` (CSS-first, v4).

## References
https://johanatan.github.io/posts/2017-04-13-hakyll-circleci.html

https://github.com/DevProgress/onboarding/wiki/Using-Circle-CI-with-Github-Pages-for-Continuous-Delivery
https://github.com/eldarlabs/ghpages-deploy-script

https://circleci.com/docs/1.0/config-sample/

## bibliography
use https://www.doi2bib.org/ and paste reference into papers/research.bib
```
```

## compress images

[jpeg](https://dev.to/feldroy/til-strategies-for-compressing-jpg-files-with-imagemagick-5fn9):
```
convert feldroy-512x512-unoptimized.jpg \
-sampling-factor 4:2:0 -strip -quality 85 -interlace JPEG -colorspace RGB -resize 1024 -auto-orient
feldroy-512x512-pagespeed.jpg
```

[png]
```
optipng -o3 vaccine_infographic_2.png
```
