# تسبيح · Tasbeeh

An electronic tasbeeh (prayer-bead counter) built with plain **HTML, CSS and JavaScript**, with no libraries.

Press **ابدأ** and the page recites the post-prayer dhikr automatically:

| Phrase | Times |
|---|---|
| سبحان الله | 33 |
| الحمد لله | 33 |
| الله أكبر | 33 |
| لا إله إلا الله وحده لا شريك له، له الملك وله الحمد وهو على كل شيء قدير | 1 |

## Features
- Black-and-gold design, right-to-left Arabic layout (Noto Kufi Arabic font)
- Progress bar and counter (`0 / 100`)
- Start and stop buttons. The start button is disabled while counting, so it can't run twice at the same time
- Responsive, so it works on phones
- Data-driven: the phrases live in one `PHASES` array, so you can add a phrase without touching the logic

## Run it
Open `index.html` in any browser.

## Concepts practiced
DOM manipulation · `setInterval` / `clearInterval` · event listeners · CSS animations · CSS custom properties · responsive layout · accessibility (`aria-live`, `role="progressbar"`)

---
Activity from the [Programming Advices](https://programmingadvices.com) course.
