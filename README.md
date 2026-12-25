# agiang.com

The whole site is one page, `index.html`. GitHub Pages publishes every change to `main`, usually within a minute or two.

**To change the text:** open `index.html` on GitHub, click the pencil, edit the words and click **Commit changes**.
Colours are at the top of the file, under `:root`. The CV link opens the copy on the lab website, so update it there.

## Forward agiang.com to the lab website instead

1. Open `index.html` on GitHub and click the pencil.
2. Replace everything in the file with this, then click **Commit changes**:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Amanda Giang</title>
<meta http-equiv="refresh" content="0; url=https://www.leap-ires.org/people.html">
<link rel="canonical" href="https://www.leap-ires.org/people.html">
</head>
<body><p><a href="https://www.leap-ires.org/people.html">Go to Amanda Giang's lab website</a></p></body>
</html>
```

3. In the lab website's `content/people.toml`, delete the line `website = "https://agiang.com"`, which would now lead back to the same page.

The domain settings stay the same. To bring this page back, open the file's **History** on GitHub, open the last version
before the forward, copy it into `index.html` and commit.

## Other files

- `404.html` sends old addresses, such as `/teaching`, to the home page
- `.nojekyll` tells GitHub to publish the files as they are
- `icon.svg` is the browser tab icon, an original drawing like the one on the page
- `nunito-sans.woff2` is the font, [Nunito Sans](https://fonts.google.com/specimen/Nunito+Sans), under the SIL Open Font License
