<h1 align="center">Season Posters</h1>

<p align="center">
  Season poster templates for <a href="https://github.com/SuFxGIT/posterama">Posterama</a>.
  Every design is drawn for season posters: Posterama tells the template which season it is
  making, so one template gives Season 1, Season 2, Specials and so on without any setup.
</p>

<p align="center">
  <img src="docs/preview.jpg" alt="The six templates on Dexter Season 3 and South Park Season 11" width="900">
</p>

## Templates

| Template | What it draws |
|---|---|
| **Season Band** | The logo with a slim chip under it holding SEASON TWO, a different colour for each season (ten, then they repeat; gold for Specials) |
| **Season Corner** | A small S1, S2 … or SP tab in the top right corner and the logo low on the poster. Nothing else |
| **Season Stack** | The logo across the top, and a small SEASON TWO in spaced Cinzel between two short hairlines at the bottom |
| **Season Spine** | A thin inset frame line, SEASON 02 running up the right side and the logo at the bottom |
| **Season Accent** | The logo with SEASON TWO under it in the art's most vivid colour, so each show gets its own accent |
| **Season Index** | A small editorial block in the top left corner (a short rule, SEASON, 02) and the logo at the bottom |

All six:

- **Know the season.** The number comes from Posterama: the season you pick in the editor,
  or each season in turn when you bulk apply with **Seasons only**.
- **Handle Specials.** Season 0 says SPECIALS (SP in Corner and Index).
- **Fit long titles.** When the title is set as text, one over 15 characters splits onto a smaller second line, at a
  subtitle or before a small word ("Georgie / & Mandy's First Marriage"), and every line
  shrinks to fit the poster width.
- **Use the logo.** Turn **Add logo** on when applying. With no logo the title is set as
  text instead.
- **Still work on a show poster.** Applied to the show itself, they leave out the season
  part.

## Add them to Posterama

**Repositories → Add Repository**, paste `https://github.com/SuFxGIT/season-posters` and
sync. The templates appear in every template picker.

## Make your own

Each template is a folder with a `template.yml` and its fonts in `resources/fonts`. The
season context the templates use (`isSeason`, `seasonNumber`, `seasonLabelWords`,
`titleLine1`, `titleLine2` …) is listed in [template-authoring.md](template-authoring.md).

## Credits

Fonts under the SIL Open Font License, with each license next to its font: Archivo Black,
Bebas Neue, Cinzel and Nunito Sans. The designs take their cues from season sets on
ThePosterDB.
