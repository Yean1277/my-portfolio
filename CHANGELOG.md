# Changelog

## Unreleased

### Changed

- Replaced X in the shared footer with the LinkedIn profile from the About page. The GitHub repository link and copyright remain unchanged.

### Fixed

- [#3, item 1](https://github.com/Yean1277/my-portfolio/issues/3) — The homepage previously painted all hero text and controls at full opacity on the first frame. On the first visit in a tab, the greeting, title, tagline, buttons and slide controls now fade in and rise 12px, starting 80ms apart. Each step uses the site's 600ms easing. Focusing a control finishes the entrance immediately.
- Return visits, reduced motion, disabled JavaScript and blocked session storage show the hero content immediately. Changing motion preferences does not replay the entrance.

### Known issue

- The homepage references `wallpaper-2.jpg`, `wallpaper-3.jpg` and `wallpaper-4.jpg`, which are missing from `public/images/wallpapers/`. Selecting those slides can leave the background blank. This predates the entrance change.
