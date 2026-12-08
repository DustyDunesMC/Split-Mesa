# Split Mesa

![Split Mesa preview](docs/preview.png)

Split Mesa is a cracked, condensed western display font. The capitals are tall, with chamfered
corners like sawn planks and small wedge-flared spurs. Every letter is weathered differently.
The A might have a proper split while the B only has a hairline crack and a chipped edge.

It works best at headline sizes: posters, signs, titles, game UI. At small sizes the cracks fade
into texture and the text stays readable.

**[Specimen and type tester](https://dustydunesmc.github.io/split-mesa/)**

## Character set

- A–Z capitals, with small caps on the lowercase keys
- Digits 0–9, all the same width, so counters and timers don't shift as they change
- All printable ASCII, plus `← → ↑ ↓ ✓ ✗ × ° … • ¢ €`
- Western European letters: `À Á Â Ã Ä Å Æ Ç È É Ê Ë Ì Í Î Ï Ñ Ò Ó Ô Õ Ö Ø Ù Ú Û Ü Ý Ÿ ß ẞ`
- 35 icons in the Private Use Area, listed below

## Download

Get the latest version from [Releases](../../releases), or take the files in `fonts/`.

- `SplitMesa-Regular.ttf` for desktop apps, games and engines
- `SplitMesa-Regular.woff` for websites

On Windows or macOS, double-click the TTF and choose Install.

## Web

```css
@font-face {
  font-family: "Split Mesa";
  src: url("SplitMesa-Regular.woff") format("woff"),
       url("SplitMesa-Regular.ttf") format("truetype");
  font-display: swap;
}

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
| `U+E000` | sheriff star | `U+E00C` | health | `U+E018` | handcuffs |
| `U+E001` | skull | `U+E00D` | stamina (camp coffee) | `U+E019` | crate |
| `U+E002` | horseshoe | `U+E00E` | ammo | `U+E01A` | pickaxe |
| `U+E003` | revolver cylinder | `U+E00F` | pocket watch | `U+E01B` | fishing rod |
| `U+E004` | spade | `U+E010` | compass | `U+E01C` | axe |
| `U+E005` | heart | `U+E011` | food | `U+E01D` | telegram |
| `U+E006` | diamond | `U+E012` | water | `U+E01E` | train |
| `U+E007` | club | `U+E013` | lock | `U+E01F` | settings cog |
| `U+E008` | gold | `U+E014` | dynamite | `U+E020` | info |
| `U+E009` | money bag | `U+E015` | hat | `U+E021` | player |
| `U+E00A` | focus target | `U+E016` | poker chip | `U+E022` | keycap frame |
| `U+E00B` | horse speed | `U+E017` | wanted poster | | |

`★ ♠ ♥ ♦ ♣` also map to the matching icons. The keycap frame is an empty key outline. Put a
letter inside it by overlapping the two with negative letter-spacing or your engine's own offsets.

## License

Split Mesa is licensed under the [SIL Open Font License 1.1](LICENSE). You can use it, modify it
and bundle it with your projects, commercial ones included. You can't sell the font on its own.
