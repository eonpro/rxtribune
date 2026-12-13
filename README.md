# rxtribune

RXTribune website (rxtribune.com).

These are the built pages, served by GitHub Pages. They are generated from the site source and uploaded here, so edit the source and rebuild rather than changing pages by hand.

## Email sign-ups

`subscribe.json` switches the "Get the brief by email" form on every page.

- On: the file carries the email service's form address (`action`) and the site key of its "I'm not a robot" check (`recaptcha`).
- Off: replace it with `{"action":""}`. The pages then say "Email sign-ups open soon."

No page needs rebuilding either way.
