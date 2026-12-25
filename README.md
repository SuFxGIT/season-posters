<h1 align="center">Posterama Templates</h1>

<p align="center">
  A starter repo for making your own <a href="https://github.com/SuFxGIT/posterama">Posterama</a>
  poster templates. Click <b>Use this template</b>, add your templates, and share them with
  everyone through Posterama's Community tab.
</p>

<p align="center">
  <img src="docs/example.jpg" alt="The Example template with a logo and with the title as text" width="900">
</p>

## Get started

1. **Make your own copy:** click the green **Use this template** button at the top of this
   page, then **Create a new repository**. Keep it **public** and name it whatever you like,
   such as `my-posterama-templates`. (Forking works too.)
2. **Copy the `Example` folder** and give the copy your template's name, like `My-Fade`.
   The folder name becomes the template's ID, so keep it short and without spaces.
3. **Edit `template.yml`** in your new folder: set `name`, `description` and `author`,
   then change the steps.
4. **Add your repo to Posterama:** **Repositories → Add Repository**, paste your repo's URL
   (`https://github.com/<you>/my-posterama-templates`) and sync. Your templates appear in
   every template picker.
5. After each change, push and click **Sync** on the Repositories page.
6. **Add the `posterama-templates` topic** to your repo (the gear next to **About**), so it
   shows up in everyone's Community tab. The [sharing guide](SHARING.md) covers the rest.

## Repo layout

```
posterama-templates/
  Example/                    ← one folder per template
    template.yml              ← required: the steps that draw the poster
    resources/
      fonts/                  ← fonts your template uses
      overlays/               ← PNG overlays, gradients, frames
      metadata/
        thumb.png             ← the picture on the template's card
  template-authoring.md       ← the full reference
```

Add as many template folders as you like. Posterama finds every folder that has a
`template.yml`.

## How a template works

Posterama starts from the poster you picked, scaled to **1000 × 1500**, and runs your
steps on it with ImageMagick, in order. Each step is a list of ImageMagick arguments:

```yaml
- name: "logo"
  condition: "hasLogo"          # only when a logo was picked
  args:
    - "("
    - "{{logoPath}}"
    - "-resize"
    - "640x240>"                # fit inside 640×240, never enlarge
    - ")"
    - "-gravity"
    - "south"
    - "-geometry"
    - "+0+150"                  # 150 px up from the bottom
    - "-composite"
```

Anything in `{{ }}` is filled in from TMDB and Plex, for example `{{title}}`, `{{year}}`,
`{{genre1}}`, `{{voteAverageRounded}}`, `{{certification}}`, `{{seasonNumber}}` or
`{{collectionMemberCount}}`. Conditions like `isTv`, `isCollection`, `year != null` or
`genre1 == "Horror"` decide which steps run.

[`template-authoring.md`](template-authoring.md) lists every variable, condition and
pattern, with worked examples.

## Tips

- **Try it locally first.** Put a template folder in Posterama's
  `/config/templates/local/` and it shows up right away, no push or sync needed.
- **Preview on many posters.** Bright, dark and busy posters all need to work. Select a
  few in Posterama and use **Apply Template…**: you see a preview of each before anything
  is saved.
- **Bundle your fonts** in `resources/fonts/` so the template looks the same on every
  server. Only include fonts whose license allows it. The Example uses DejaVu Sans, which
  is free to share (license in `Example/resources/fonts`).
- **Add a thumbnail** at `resources/metadata/thumb.png` (2:3, like a poster). The easiest
  way: render a poster with your template in Posterama and use that.
- **Plan for no logo.** Not every title has one. Draw the title as text when `!hasLogo`,
  like the Example does.

## Share your templates

Your repo is public, so anyone can add it to their Posterama. With the `posterama-templates`
topic it shows up in Posterama's **Community** tab, where people add it in one click.

**[Read the sharing guide →](SHARING.md)** It covers testing, thumbnails, fonts you're
allowed to share, the `posterama-templates` topic, and getting a template into the defaults.

## Examples

[posterama/posterama-templates](https://github.com/posterama/posterama-templates) has 15 finished
templates (fades, floating cards, duotones, collection posters) to learn from.
[DarkMatte Variations](https://github.com/SuFxGIT/darkmatte-variations) and
[Musikmann Variations](https://github.com/SuFxGIT/musikmann-variations) are packs made from this
starter, the way yours will be.

## License

The starter (the README, guides and the `Example` template) is MIT licensed: copy it, change
it, and publish your templates under any license you like. DejaVu Sans keeps its own free
license, in `Example/resources/fonts`.
