# trei.no brand system

The wordmark and the app icon of trei.no, part of [actuar.group](https://actuar-group.github.io/brand-system/), with their usage rules and every file ready to download.

`index.html` is the brand system page (in Portuguese), live at https://trei-no.github.io/brand-system/.

## The idea

Black or white, and one green dot. The name is the address: "trei.no" reads as *treino* (training, in Portuguese) and is typed as the domain. The dot that splits it is the only place where the brand takes color.

## Structure

```
.
├── index.html      Brand system page
├── wordmark/       The name on one line
├── stacked/        The name on two lines, "trei" over ".no"
└── icon/           The app icon and the favicon
```

### wordmark/ · the name on one line

| File | Use |
|---|---|
| `trei-no-wordmark-on-light` | Ink letters, green dot (`#2FBF4A`), on white and light backgrounds. **Default.** |
| `trei-no-wordmark-on-dark` | White letters, green dot (`#4CE364`), on dark backgrounds. |
| `trei-no-wordmark-mono-ink` | One color, ink. On the brand green and in one-color print. |
| `trei-no-wordmark-mono-white` | One color, white. On photos and dark colors. |

SVG, PNG (transparent background, 2400 px wide) and PDF (vector).

### stacked/ · the name on two lines

The same four versions, named `trei-no-stacked-*`. Use it when the space is square or narrow: when the width is less than three times the height. It is the form that goes inside the icon.

SVG, PNG (1400 px wide) and PDF.

### icon/ · the app icon

| File | Use |
|---|---|
| `trei-no-app-icon` | Flat green icon, as published in the stores today. SVG and PNG (1024 px). |
| `trei-no-icon-glass-green` | Green glass, the icon of the new app. **Default.** PNG 1024 px. |
| `trei-no-icon-glass-onyx` | Onyx glass, white letters, green dot. **Reward**, PNG 1024 px. |
| `trei-no-icon-glass-onyx-white` | Onyx glass, all white. One-color variation, not part of the reward. PNG 1024 px. |
| `favicon.ico` | The flat icon, 16 to 64 px. |

Green is the brand: it is the store icon, flat today and in glass in the new app. Onyx is the reward: the user unlocks it in the app as an achievement and switches the icon on their own phone.

## Where the drawing comes from

The letters are the brand's own drawing, shipped as artwork: the horizontal and the stacked vectors are the ones used in the trei.no design files, with the same paths and colors. Do not set the name in a font.

Three things in this kit are not settled official files:

- The glass icons are renders from the icon study for the new app. The stores still show the flat green icon, and the onyx reward is not in the app yet.
- The flat icon SVG was rebuilt for this kit from the stacked wordmark on the green gradient (`#8CF29B` to `#4CE364`), matching the published icon. It is not the store's original file.
- The `mono-white` versions were added for this kit.

## Colors

| Name | Hex | Use |
|---|---|---|
| Green | `#4CE364` | The brand color. Actions, highlights, and the dot on dark backgrounds. |
| Dot green | `#2FBF4A` | The dot of the wordmark on light backgrounds. |
| Treino blue | `#0C1420` | App background, and text on green. |
| Ink | `#0A0A0A` | Letters of the wordmark on light backgrounds and on green. |
| Deep green | `#2E9E4C` | Pressed state, large green text on white (3.44:1). |
| Text green | `#1F7A37` | Links and small text on white (5.39:1). |

The green is light: white on it measures 1.68:1, so text on green is dark (Treino blue, 10.98:1). Bittersweet `#EF466F`, yellow `#F2C94C`, purple `#8756CE` and blue `#2E8BF5` mark states inside the product only.

## Rules

- Only the dot takes color. The letters are black or white.
- The dot changes green with the background: `#2FBF4A` on light, `#4CE364` on dark.
- On the brand green, use one color: the ink version.
- Horizontal first. Stacked when the width is less than three times the height.
- Keep a clear space around the logo equal to the height of the letter "o".
- Minimum size: 16 px tall on screen and 5 mm in print for the horizontal. Below that, use the icon.
- Always lowercase, in running text too: trei.no.
- Do not stretch, slant, rotate, outline or add shadow. Choose the file by the background color; never recolor by hand.

The clear space, the minimum size, the stacking threshold and the lowercase rule were defined with this kit and can be revised.

## Typography

Satoshi (Fontshare), weights 400, 500, 700 and 900, for the app and for every piece of text. The logo is not Satoshi.

## Download

The whole kit in one file: [trei-no-brand-kit.zip](https://github.com/trei-no/brand-system/releases/latest/download/trei-no-brand-kit.zip). It is rebuilt on every change to `main`.

## Brand systems of the group

- actuar.group: https://actuar-group.github.io/brand-system/
- Actuar: https://actuar.github.io/brand-system/
- Toletus: https://toletus.github.io/brand-system/
- FácilFit: https://facilfit.github.io/brand-system/
- Ediz: https://edizeducation.github.io/brand-system/
- Pague.lá: https://paguela.github.io/brand-system/
