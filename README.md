# Metal

An AI mock interviewer for developers. You answer technical interview questions out loud, and every
answer gets a score out of 10, the points you missed and a stronger way to say it.

> **Status:** the landing page is done. The web app (voice interview, scoring and reports) is in progress.

![Metal landing page](landing/share.jpg)

## Landing page

A static page in plain HTML, CSS and JavaScript, with no build step.

- **Voice orb and metal background:** two WebGL fragment shaders. A 14-second script plays one
  question, answer and score; in the app, the orb will follow the live voice level.
- **Performance:** animation runs on `requestAnimationFrame` and stops when the hero is off screen
  (`IntersectionObserver`) or the tab is hidden. The background draws at half resolution, every other frame.
- **Accessibility:** a pause button for the looping animation (WCAG 2.2.2), a still frame under
  `prefers-reduced-motion`, a CSS fallback without WebGL, visible keyboard focus, and a FAQ built on
  native `<details>` elements.
- **Layout:** a 12-column grid. Section heads, the report window and the FAQ split on the same column line.
- **Sections:** hero, how it works, a sample report, topics, questions and a closing call to action.

## Run it locally

```bash
cd landing
python3 -m http.server 8000
# open http://localhost:8000
```

Serve it over HTTP: browsers block ES modules on `file://`.

## Structure

```
landing/
  index.html    markup, page styles and the WebGL script
  assets/       MIT-licensed UI kit: base styles, motion and layout helpers
  favicon.svg
  share.jpg     social preview image
```

## Roadmap

- Next.js app with sign-up and sign-in
- Postgres for users, interviews and reports
- Voice: speech-to-text for answers, text-to-speech for questions
- LLM scoring against the key points of each question

## Credits

- UI kit in `landing/assets`: MIT License, see [`landing/assets/LICENSE`](landing/assets/LICENSE)
- Icons: [Simple Icons](https://simpleicons.org) (CC0) and [Lucide](https://lucide.dev) (ISC).
  Product names and logos are trademarks of their owners.
- Fonts: Mona Sans and Geist Mono from Google Fonts (SIL Open Font License)
