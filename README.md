<h1 align="center">Season Posters</h1>

<p align="center">
  Season poster templates for <a href="https://github.com/SuFxGIT/posterama">Posterama</a>.
  Every design is drawn for season posters: Posterama tells the template which season it is
  making, so one template gives Season 1, Season 2, Specials and so on without any setup.
</p>

<p align="center">
  <img src="docs/preview.jpg" alt="The four templates: Dexter Season 3 and South Park Season 12" width="900">
</p>

## Templates

| Template | What it draws |
|---|---|
| **Season Numeral** | A huge season number in Bebas Neue, with SEASON spaced out above it and the show title on top |
| **Season Band** | A colour band across the lower poster with SEASON TWO inside it and the title above. Each season has its own colour (ten, then they repeat); Specials are gold |
| **Season Corner** | A square tab in the top right corner with S1, S2 … or SP, and the title with SEASON TWO low on the poster |
| **Season Stack** | Classic Cinzel: the title across the top, and at the bottom SEASON between two thin rules over the number spelled out (ONE, TWELVE …) |

All four:

- **Know the season.** The number comes from Posterama: the season you pick in the editor,
  or each season in turn when you bulk apply with **Seasons only**.
- **Handle Specials.** Season 0 says SPECIALS (or SP in the corner tab).
- **Fit long titles.** A title over 15 characters splits onto a smaller second line, at a
  subtitle or before a small word ("Georgie / & Mandy's First Marriage"), and every line
  shrinks to fit the poster width.
- **Need no logo.** The title is set as text.
- **Still work on a show poster.** Applied to the show itself, they draw only the title in
  the same style.

## Add them to Posterama

**Repositories → Add Repository**, paste `https://github.com/SuFxGIT/season-posters` and
sync. The templates appear in every template picker.

## Make your own

Each template is a folder with a `template.yml` and its fonts in `resources/fonts`. The
season context the templates use (`isSeason`, `seasonNumber`, `seasonLabelWords`,
`titleLine1`, `titleLine2` …) is listed in [template-authoring.md](template-authoring.md).

## Credits

Fonts under the SIL Open Font License, with each license next to its font: Bebas Neue,
Archivo Black, Cinzel and Nunito Sans.
