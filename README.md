# e-NABLE at W&L website

The one-page site for our student group at Washington and Lee that prints, assembles and adjusts prosthetic hands from e-NABLE's open designs. Live at [onionviolet.github.io/enable-wlu-site](https://onionviolet.github.io/enable-wlu-site/).

![The top of the page: a headline beside the team photo, then three candid photos of members at work](docs/assets/site.png)

## Huh?

We're a small group of W&L students building prosthetic hands at the IQ Center, and we needed somewhere to point people who ask "what is that thing you're printing?" This is that place. It's for curious students (any major, no CAD needed) and for anyone who lands on our Instagram and wants more than a grid of photos.

I wanted it to lead with the people, not a mission statement. The e-NABLE quote is there, attributed and a bit smaller, but the first thing you see is us.

## The fun parts

- **People first.** A plain student headline, the team photo, then three candid shots of members at work. Nobody posed in front of a banner.
- **A sideways build gallery.** Four build photos and a short video scroll in one row, snapping photo to photo. On a phone the next one peeks in so you know to swipe. It works by touch, trackpad and keyboard with no JavaScript, and prev/next buttons show up if JS is on.
- **A silent video that waits for you.** Two fingers closing on a half-built hand. It doesn't load or autoplay until you press play.
- **No captions, on purpose.** I took them out because the wording might be wrong. Alt text only says what's visible.
- **Careful about what it claims.** No build counts, no recipients, no partnerships. The quote is about the global e-NABLE community and the page says so. The FAQ points hand requests to the e-NABLE Hub instead of pretending we take them.
- **One self-hosted font and nothing else.** Source Serif 4 for the headline, system fonts for the rest. No trackers, no third-party requests.
- **Behaves.** It stays readable with JS off, with reduced motion on, and in dark mode (it stays light). I check it at 320, 390 and 1440 px.

## How?

Static HTML, CSS and a 47-line `site.js`. No build step, no backend, no accounts. GitHub Pages serves the `docs/` folder from `main`. Photos come in two sizes with `srcset`, and below-the-fold ones are lazy-loaded.

## Run it

1. Clone the repo.
2. Serve the folder:

   ```sh
   python3 -m http.server 8770 --bind 127.0.0.1 --directory docs
   ```

3. Open http://127.0.0.1:8770/.

Pushing to `main` redeploys the live page, so preview first.

To add or swap a photo, [MEDIA.md](MEDIA.md) has the steps and the consent and provenance list. `tools/prepare_media.py` resizes originals into `docs/media/` (needs Pillow and macOS `sips`). The originals live in the club's Box folder, not here.

## Jank

- The only contact route is Instagram. There's no confirmed inbox or meeting schedule, so the page doesn't invent one.
- Whoever runs the club next needs access to both this repo and the Instagram account. I haven't set up a group-owned handover yet, so do that before the officers change.
- Photo and video credits are "group members, used with permission". MEDIA.md tracks who agreed.

Agents and contributors: read `CLAUDE.md` if you have it, and keep claims on the page as modest as they are now.

## License

No license file, so all rights reserved on the code and photos. Source Serif 4 is under the SIL Open Font License (copy in `docs/fonts/`). The e-NABLE name and mission quote belong to [Enabling the Future](https://enablingthefuture.org/).
