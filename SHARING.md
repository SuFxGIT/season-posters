# Share your templates

This guide takes you from this starter to templates anyone can add to their Posterama in
one click. It takes about ten minutes, plus the time you spend designing.

## 1. Make your own repo

On the [starter repo](https://github.com/SuFxGIT/posterama-templates), click the green
**Use this template** button, then **Create a new repository**.

- Pick a name, like `my-posterama-templates` or `retro-posters`.
- Keep it **public**. Posterama can only find and sync public repos.

This gives you a clean repo of your own with just the `Example` template and these guides.
Prefer forking? The **Fork** button works too, and the rest of this guide is the same.

## 2. Make your templates

- Copy the `Example` folder once per template and rename each copy. The folder name
  becomes the template's ID, so pick a short name without spaces (`Soft-Fade`, not
  `my new template v2`). **Don't rename the folder later**: people who already use it would
  lose it.
- Edit each `template.yml`: `name`, `description`, `author`, `version`, then the steps. The
  [authoring guide](template-authoring.md) has every option.
- Delete the `Example` folder when you no longer need it, or keep it as a reference.

## 3. Test before you publish

- Put a copy of your template folder in Posterama's `/config/templates/local/` to try it
  without pushing.
- In Posterama, select a handful of posters (bright, dark, busy, a title without a logo, a
  TV show, a collection) and use **Apply Template…**. Look at every preview.
- Templates must work for anyone, so:
  - **Fonts:** bundle them in `resources/fonts/`, and only fonts whose license allows
    sharing ([Google Fonts](https://fonts.google.com) are all fine). Never commit paid or
    system fonts like Arial or Helvetica.
  - **Images:** overlays and textures must be your own or free to share.
  - **No logo:** draw the title as text when `!hasLogo`, like the Example does.

## 4. Add a thumbnail

Every template needs `resources/metadata/thumb.png`, a poster-shaped (2:3) picture of the
template in use. The Community tab shows it, and so does Posterama's Templates page.

The easiest way: in Posterama, open a poster with your template, click **Generate
Preview**, right-click the preview to save it, and resize it to about 600 × 900.

## 5. Describe your repo

- Replace this repo's `README.md` with your own: what your templates look like (a picture
  helps a lot), and who made them.
- On your repo's page, click the gear next to **About** and add a short description.
  Posterama's Community tab shows it under your repo's name.

## 6. Push

Commit and push to your repo's default branch. That's all it takes to publish.

## 7. Show up in Posterama's Community tab

Posterama's **Community** tab lists shared template repos and lets anyone add one with a
single click. To appear there, give your repo the **`posterama-templates` topic**:

1. On your repo's page, click the gear next to **About**.
2. Under **Topics**, type `posterama-templates` and press Enter.
3. Click **Save changes**.

That's it. (Forks of the starter or of
[posterama/posterama-templates](https://github.com/posterama/posterama-templates) are also
picked up once you push to them, but the topic is the sure way.)

The list refreshes about once an hour, or right away with **Refresh** on the Community tab.

## 8. Share the link

Anyone can also add your templates by hand: **Repositories → Add Repository** and your
repo's URL, for example `https://github.com/you/posterama-templates`. Post the link
wherever people talk about Plex posters.

## 9. Keep it working

- People who added your repo get your changes on their next sync. Test before you push.
- Raise `version` in `template.yml` when you change how a template looks.
- Keep folder names the same. A rename is a new template to everyone else.

## Want your template in the defaults?

The templates everyone sees first live in
[posterama/posterama-templates](https://github.com/posterama/posterama-templates). To
suggest one, fork that repo, add your template folder (with its thumbnail and freely
licensed fonts), and open a pull request with a few example posters.
