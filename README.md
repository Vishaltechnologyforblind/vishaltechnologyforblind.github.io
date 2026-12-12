# Vishal Technology for Blind — website

This repository is the site itself. GitHub Pages publishes `index.html` from
`main`, so a commit here is live within a minute or two.

## Tool-Box.apk is a pinned copy

The Download Tool Box button does not link to GitHub. It links to
`Tool-Box.apk`, the file sitting next to `index.html` in this repository, so a
phone saves it from the same address as the page and no redirect or third-party
host is involved.

Because it is a copy, it does not follow new releases. Whenever a new Tool Box
version is published, replace `Tool-Box.apk` here with the new release asset,
keep the file name exactly as it is, commit, and check that
https://vishaltechnologyforblind.github.io/Tool-Box.apk serves the new file.
Until then the button hands out the old version.

Hidden TTS is different: its APK is about 116 MB and GitHub refuses files over
100 MiB, so its button points at the release on GitHub instead.
