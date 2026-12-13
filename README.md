# Split Mesa

![Split Mesa preview](docs/preview.png)

Split Mesa is a cracked, condensed western display font. The capitals are tall, with chamfered
corners like sawn planks and small wedge-flared spurs. Every letter is weathered differently.
The A might have a proper split while the B only has a hairline crack and a chipped edge.

It works best at headline sizes: posters, signs, titles, game UI. At small sizes the cracks fade
into texture and the text stays readable.

**[Specimen and type tester](https://dustydunesmc.github.io/Split-Mesa/)**

## Weights

| Weight | Name | | Weight | Name |
|---|---|---|---|---|
| 100 | Thin | | 600 | SemiBold |
| 200 | ExtraLight | | 700 | Bold |
| 300 | Light | | 800 | ExtraBold |
| 400 | Regular | | 900 | Black |
| 500 | Medium | | | |

Heavier weights are a little wider so the counters stay open, and they carry more weathering so
the cracks still show at heading sizes. Tops and baselines are never ruler-straight, and every letter sits a little differently, like hand-set wood type.

Load each weight you use. If a weight is missing, browsers and apps fake it by thickening a lighter
one, which fills in the cracks.

## Character set

- A–Z capitals, with small caps on the lowercase keys
- Digits 0–9, all the same width, so counters and timers don't shift as they change
- All printable ASCII, plus `← → ↑ ↓ ✓ ✗ × ° … • ¢ €`
- Western European letters: `À Á Â Ã Ä Å Æ Ç È É Ê Ë Ì Í Î Ï Ñ Ò Ó Ô Õ Ö Ø Ù Ú Û Ü Ý Ÿ ß ẞ`
- 66 icons in the Private Use Area, listed below

## Map and interface icons

Besides the font, Split Mesa comes with 29 standalone icons in the same stamped style, made for
maps and app interfaces. They are bolder and simpler than the font's icons, so they read at 11 to 26 px.

![Map icons on terrain colours](icons/preview.png)

- [`icons/svg/`](icons/svg): 24×24 viewBox, solid white, one path per icon, no outline
- [`icons/png/`](icons/png): 64×64, white on transparent

The icons are white so you can colour them and add an outline in code; that way they read on any
background. Each SVG has a `<title>` with its label.

| File | Icon | File | Icon |
|---|---|---|---|
| `city` | city | `outlaw-hideout` | outlaw hideout |
| `town` | town | `camp` | camp area |
| `hamlet` | hamlet | `story-site` | story site (burned homestead) |
| `railway-station` | railway station or siding | `homestead` | homestead (windmill) |
| `semaphore` | semaphore signal | `waypoint` | player waypoint |
| `turntable` | turntable | `mine` | mine |
| `rail-engineering` | cuttings, embankments, rail bridges | `estate` | estate or landmark |
| `road-bridge` | road bridge | `penitentiary` | penitentiary |
| `coaching-inn` | coaching inn (stagecoach) | `ui-close`, `ui-plus`, `ui-minus` | close, plus, minus |
| `boat-landing` | boat landing (anchor) | `ui-show-whole-map`, `ui-chevron`, `ui-copy` | show whole map, fold (points down), copy |
| `lake` | lake or water | `fort` | fort |
| `battlefield` | battlefield (crossed sabers) | `factory` | factory |
| `ui-view-switch` | view switch (layers) | | |

## Download

Get the latest version from [Releases](../../releases), or take the files in `fonts/`.

- `SplitMesa-<Weight>.ttf` (Thin to Black) for desktop apps, games and engines
- `SplitMesa-<Weight>.woff` for websites

Install all the TTFs on Windows or macOS and they show up as one family, Split Mesa, with nine weights.

## Web

```css
@font-face {
  font-family: "Split Mesa";
  font-weight: 400;
  src: url("SplitMesa-Regular.woff") format("woff"),
       url("SplitMesa-Regular.ttf") format("truetype");
  font-display: swap;
}
@font-face {
  font-family: "Split Mesa";
  font-weight: 700;
  src: url("SplitMesa-Bold.woff") format("woff"),
       url("SplitMesa-Bold.ttf") format("truetype");
  font-display: swap;
}
/* repeat for 100 Thin, 200 ExtraLight, 300 Light, 500 Medium,
   600 SemiBold, 800 ExtraBold and 900 Black */

h1 {
  font-family: "Split Mesa", Impact, sans-serif;
}
```

Icons are regular characters, so they take the text color and size:

```html
<h1>&#xE017; Wanted</h1>
<p>&#xE00C; 100 &#xE00D; 80 &#xE008; 1,250</p>
```

## Icons

| Code | Icon | Code | Icon | Code | Icon |
|---|---|---|---|---|---|
| `U+E000` | sheriff star | `U+E016` | poker chip | `U+E02C` | duel |
| `U+E001` | skull | `U+E017` | wanted poster | `U+E02D` | vault |
| `U+E002` | horseshoe | `U+E018` | handcuffs | `U+E02E` | scales |
| `U+E003` | revolver cylinder | `U+E019` | crate | `U+E02F` | anvil |
| `U+E004` | spade | `U+E01A` | pickaxe | `U+E030` | antlers |
| `U+E005` | heart | `U+E01B` | fishing rod | `U+E031` | wheat |
| `U+E006` | diamond | `U+E01C` | axe | `U+E032` | lasso |
| `U+E007` | club | `U+E01D` | telegram | `U+E033` | campfire |
| `U+E008` | gold | `U+E01E` | train | `U+E034` | lantern |
| `U+E009` | money bag | `U+E01F` | settings cog | `U+E035` | sun |
| `U+E00A` | focus target | `U+E020` | info | `U+E036` | moon |
| `U+E00B` | horse speed | `U+E021` | player | `U+E037` | thermometer |
| `U+E00C` | health | `U+E022` | keycap frame | `U+E038` | bottle |
| `U+E00D` | stamina (camp coffee) | `U+E023` | warning sign | `U+E039` | drop |
| `U+E00E` | ammo | `U+E024` | speech | `U+E03A` | key E |
| `U+E00F` | pocket watch | `U+E025` | treasure map | `U+E03B` | key F |
| `U+E010` | compass | `U+E026` | scroll | `U+E03C` | key Q |
| `U+E011` | food | `U+E027` | hourglass | `U+E03D` | key R |
| `U+E012` | water | `U+E028` | rodeo buckle | `U+E03E` | key Shift |
| `U+E013` | lock | `U+E029` | posse | `U+E03F` | key Space |
| `U+E014` | dynamite | `U+E02A` | skeleton key | `U+E040` | left click |
| `U+E015` | hat | `U+E02B` | revolver | `U+E041` | right click |

`★ ♠ ♥ ♦ ♣` also map to the matching icons. All icons are drawn in a woodcut style: hand-cut
outlines, an engraved highlight on thick shapes and a little worn ink. The keycaps (U+E03A to U+E03F)
have the letter cut out; the empty keycap frame (U+E022) is for other keys.

## License

Split Mesa, including the icons in `icons/`, is licensed under the [SIL Open Font License 1.1](LICENSE). You can use it, modify it
and bundle it with your projects, commercial ones included. You can't sell the font on its own.
