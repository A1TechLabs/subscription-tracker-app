# Ada's Subscription Tracker

A single-file subscription tracker web app. The app stores each person's subscription list locally in their browser; lists are not shared or synced.

## Open the published app

[Open Subscription Tracker](https://a1techlabs.github.io/subscription-tracker-app/)

GitHub Pages serves the site's homepage from a file named exactly `index.html` in the repository root. The current repository has `Index.html` (capital **I**) and `Ada's Subscription Tracker v1.0.html`. Filenames are case-sensitive on GitHub Pages, so to make `Index.html` the homepage, rename it to lowercase `index.html`:

1. In the repository, open `Index.html` and select the pencil (**Edit this file**) button.
2. Change the filename at the top to `index.html`, then commit the change to `main`.
3. Open **Settings → Pages** and confirm the source is **Deploy from a branch**, branch `main`, folder `/ (root)`. If those settings are already selected, there is no need to save them again.
4. Allow a few minutes for Pages to deploy, then refresh the app link. If an older page still appears, try a hard refresh or a private/incognito window.

Keep any separately named `.html` copy in the root to retain it as a previous/downloadable version; it will not replace the homepage. Do not rename or overwrite a versioned copy unless you intend to change that archived file.

## Using the tracker

1. Enter a subscription name, price, billing cycle, and renewal date, then choose **Add subscription**.
2. Use the edit or remove buttons beside a subscription to change or delete it.
3. Choose **Export backup** to save a copy of your list. Use **Import backup** to restore it or move it to another browser.

Subscription data is stored per browser and device. It is not automatically transferred when you switch browsers or devices; use **Export backup** and **Import backup** to move a list. Clearing browser data may remove the locally stored list, so keep a backup if it matters.

## Install or bookmark it

Open the published app link in a browser and follow the instructions for that browser:

- **Android — Brave:** Tap the menu, then choose **Install** or **Create shortcut**.
- **Android — Chrome:** Tap **⋮**, then **Install app** or **Add to Home screen**.
- **Android — Samsung Internet:** Tap **☰ Menu**, then **Add page to** → **Home screen**.
- **Android — Firefox:** Tap the menu, then **Add to Home screen**.
- **iPhone or iPad:** In Safari, tap **Share**, then **Add to Home Screen**. If needed, open the link in Safari first.
- **Computer — Chrome or Edge:** Use the install icon in the address bar, or the browser menu's **Install this site as an app** option.
- **Other browsers:** Bookmark the app link; install options vary.

## Versions and releases

A separately named HTML file is a saved copy of the app. A GitHub **release** is an optional labeled snapshot of the repository, usually tied to a version tag (for example, `v1.0`), that can be shared or downloaded. Making a release does not change which file GitHub Pages serves; Pages continues to use the root `index.html`.

## Share the app

Send someone this link: https://a1techlabs.github.io/subscription-tracker-app/

The site is public, so anyone with the link can open it. Each person's subscription list remains private to their own browser unless they choose to export and share a backup.
