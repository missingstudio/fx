# flood

A one-page site for [fx](https://fx.sh), Vercel Labs' tiny coding agent. The page is flooded with
blood: it pours over the mark, runs down the wall around the text, and collects in a pool at the foot.
The scrollbar is a run of blood too.

Written in [Blood](https://blood-lang.org) with [blood-web](https://github.com/anomalyco/blood-web).
No JavaScript was written for it.

## Run it

You need Blood 0.0.30 and the `blood-web` command from the revision pinned in `ui/package.blood`.

```sh
blood-web build --motion                                # writes target/dist
bun ~/blood-web/js/serve.mjs target/dist 4173           # or any static file server
blood test && blood check && blood lint
```

Canonical links and the social card need an absolute address. It's `https://fx.missing.studio` unless you
build with `FLOOD_ORIGIN=https://somewhere.else`.

## Put it online

`target/dist` is plain files, so any static host will do. `wrangler.jsonc` puts it on Cloudflare Workers at
`fx.missing.studio`, with no server code:

```sh
npx wrangler login --device                             # once, approved in any browser
blood-web build --motion && npx wrangler deploy
```

## Where things are

| | |
| --- | --- |
| `site/` | The page: copy, markup, CSS, and the program that writes it all out |
| `ui/` | The islands, compiled to one Wasm module. Each canvas is one file |
| `ui/facts.blood` | Every number on the page |
| `public/` | Fonts, the social card and the touch icon. Both images are crops of the page itself |
| `vendor/` | blood-web's WebGL2 script, which it doesn't bundle by itself |

## How the blood works

The motion is worked out on the CPU, in Wasm, and sent to WebGL2 as small grids of thickness. One
function in `ui/gore.blood` lights all of it, so every canvas shows the same liquid: bright where it's
thin, nearly black where it's deep, with two lamps reflected in it.

- **The pour** (`hero`, `liquid`) is several hundred soft beads that push apart when crowded and pull
  together when not. They collide with a distance field of the fx mark. Where they touch it they leave
  streaks (`film`), and where they fall in the pool they make rings (`pool`). Blood that passes behind
  the words is drawn dark, so they stay readable.
- **The runs down the page** (`flow`, `wall`) are up to 1,150 of the same beads on a wall that holds
  on to them. One alone sticks. A crowd gets heavy and runs, leaves a trail, and shrinks as it goes.
  The page's text and panels are measured and become boxes to run around: anything marked
  `data-dry`.
- **The scroller** (`gauge`) is one shape on a spring whose tip is the scroll position.

Simulations move in fixed steps, so a slow machine sees slower blood and not different blood. Nothing
runs while it's off screen. With reduced motion, each picture is worked out once and stands still. Without
WebGL or JavaScript, `site/css/still.css` draws flat versions of everything.

## Where the numbers come from

All of them describe fx 0.0.21, released 2026-12-18.

- **Sizes** are the bytes of the unpacked `fx` binary in each official release archive, and of `bin/node`
  in the official Node 24.24.0 archive for the same platform. 1 MiB is 1,048,576 bytes.
- **Times** are medians of 150 runs each, taken in turns after 5 warm-ups, from spawn to exit, with a
  fresh home directory. The machine was a 4-core AMD EPYC (Milan) VM with Linux 7.0, Node 24.24.0 and
  Python 3.14.4. They cover commands that start, print and exit. Opening fx's interactive prompt wasn't
  measured.
- **The 2 ms line** is the limit that fx's own CI puts on its benchmarked commands on Linux.
- **The well** uses the formula and the example from fx's docs: 100,000 usable tokens, 20,000 of them fixed.

## Credits

- The idea of blood that flows through a page comes from [orcblood.dev](https://www.orcblood.dev), and of
  a scrollbar that bleeds from [systole.parbez.me](https://systole.parbez.me). No code was taken from either.
- The fx mark belongs to Vercel. Geist Mono is under the SIL Open Font License, in `public/fonts/OFL.txt`.
  `vendor/blood-gpu.min.js` is from blood-web, under the MIT license next to it.
