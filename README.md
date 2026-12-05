# Tracy Irwing: portfolio

A one-page portfolio for Tracy Irwing, an audiovisual production professional (director, editor, first AD, camera) in Nicosia, Cyprus.

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/
```

React + Vite + Tailwind CSS v4.

## Where things live

- `src/components/ui/easel-showcase-template.tsx`: the whole page. The text is written into the JSX. The lists near the top (`ARCHIVE`, `DECK_IMG`, `WALL`, `CLIENTS`, `NAV`, `LINK`) hold the films, links and pictures.
- `public/tracy/`: every picture, as WebP. The stills come from Tracy's YouTube and Drive videos (`*_f1..3` are extra frames from each video). The set and festival photos come from her shared Drive folder.
- To add a film, put a `.webp` in `public/tracy/`, then add a row to `ARCHIVE` with its file name (without `.webp`), title, role and link.

## Sections

1. **Hero:** "Stories told, frame by frame." A fanned deck of film stills.
2. **Selected work:** the deck deals down a staircase.
3. **Out of Focus:** a featured short film, with a three-picture slider.
4. **Screened and made with:** festivals and studios.
5. **About:** the paragraph inks in, then set photos file into a folder beside "Hi, I'm Tracy."
6. **Frames:** two drifting bands of video stills.
7. **Featured films:** Against the Flow, Sailor Song, Can't Catch Me Now and Crew Loose.
8. **Filmography:** all 17 productions, each linking to its video.
9. **Behind the camera:** a portrait wall.
10. **Credits:** productions, festival selections and awards.
11. **Lime marquee, contact and CV cards, footer.**

## Credit

The design and motion come from the [Easel Showcase Template](https://github.com/Kedhareswer/21stdev-my-components) by Kedhareswer Naidu, under the MIT License (see `LICENSE`). The embedded font is a subset of Inter Tight (OFL).
