# Changelog

Every numbered version of the personal page (https://muraliprasanth.github.io/me/) and what it changed, newest first. The version shows on the
site. To number a new one, commit the change, then:

```
python3 -I tools/release.py patch|minor|major "What changed, in one line"
git push origin HEAD --follow-tags
```

and deploy. patch = a fix, minor = a new feature or a visible change, major = a redesign. The script
updates VERSION, this file and the version on the pages, and makes one commit and one tag.

<!-- new versions go below this line -->

## v1.0.0 (2026-11-22)

- First numbered version: the site as it stood on 22 Nov 2026 (commit 92a1c79). The version shows on the sign-in screen; `build.mjs` in `portfolio-me` reads it from this repo's VERSION.
