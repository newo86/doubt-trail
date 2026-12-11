# Putting The Doubt Trail online

The game is already in this repository. Three things are left, all done on github.com and at your domain provider.

## 1. Make the repository public

Free GitHub Pages only works for public repositories.

**Settings → General →** scroll to the **Danger Zone** → **Change visibility → Make public**.

## 2. Turn on GitHub Pages

**Settings → Pages →** under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.

After a minute or two the game is live at `https://newo86.github.io/doubt-trail/`.

## 3. Use your own domain (for example game.owenlynchtherapy.com)

1. In **Settings → Pages → Custom domain**, type the address you want (for example `game.owenlynchtherapy.com`) and **Save**.
2. Where your domain's DNS is managed (your registrar or website host), add a record:
   - Type: **CNAME**
   - Name: **game**
   - Value: **newo86.github.io**
3. Wait for it to connect (anything from a few minutes to a few hours), then tick **Enforce HTTPS** in Settings → Pages.

## Updating the game later

Replace `index.html` in this repository (Add file → Upload files). The site updates within a couple of minutes, and players keep their stars.
