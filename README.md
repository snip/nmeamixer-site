# nmeaMixer public site

Static GitHub Pages site for the nmeaMixer Android app (package `org.nmeamixer`), used for the Google Play listing’s required public links.

Live site: https://snip.github.io/nmeamixer-site/

- [Home](https://snip.github.io/nmeamixer-site/)
- [Privacy policy](https://snip.github.io/nmeamixer-site/privacy.html)
- [Support](https://snip.github.io/nmeamixer-site/support.html)

The contact email is not set yet. It appears as the placeholder `CONTACT_EMAIL_TBD` (highlighted on the Privacy policy and Support pages). Replace it in every file with one command from the repository root:

```sh
sed -i 's/CONTACT_EMAIL_TBD/your@email.example/g' index.html privacy.html support.html README.md
```

This repository is public on purpose. It does not contain the private app source.
