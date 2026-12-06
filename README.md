# Cosplay Organizer — website

Static site for the **Cosplay Organizer** app: a landing page
(`index.html`) and the **privacy policy** (`privacy.html`) that the Google
Play listing requires.

## About the app

Cosplay Organizer is a private-by-design companion app for cosplayers.
No account, no ads, no tracking — everything is stored in an encrypted
database on the device.

### Features

- **Collection & wishlist** — owned cosplays and wanted ones, with custom
  sublists (cosplayed, ordered, …) and filters by shop, series and source
  type.
- **Photos with categories** — per cosplay: inspo, progress, results…
  viewable full screen with swipe and pinch-zoom.
- **To-dos & material lists** — what still needs doing, what to buy and
  where (with shop links), per cosplay.
- **Photoshoots** — location, season, date, photographer contact and pose
  inspiration galleries.
- **Conventions & meetups** — one calendar with tickets, preparation
  checklists and the cosplays you plan to wear.
- **Themes** — light/dark and a free accent color choice.
- **7 languages** — English, Nederlands, Français, Deutsch, Português,
  Español, Italiano.
- **Encrypted backups** — one file with everything, optionally protected
  with a password (AES), shareable between devices.

## Before publishing

- [ ] Replace `[CONTACT-EMAIL]` in `privacy.html` with the support email you
      want shown publicly (for a company account, a company address like
      `support@yourcompany.be` is best).

## Publish on GitHub Pages

1. Create a **public** GitHub repository, e.g. `cosplay-organizer-site`.
2. Push this folder to it:

   ```
   git remote add origin https://github.com/marciox25/cosplay-organizer-site.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`, save.
4. After a minute the site is live at
   `https://marciox25.github.io/cosplay-organizer-site/`.

The privacy policy URL for the Play Console is then:

```
https://marciox25.github.io/cosplay-organizer-site/privacy.html
```
