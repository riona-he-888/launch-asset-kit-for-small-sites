# Launch Asset Kit for Small Sites

> **Disclosure:** I work on VibUI, a paid library of website prompts. It's linked once, under "Other resources". The kit is CC0, so copy anything.

Launch day. The page is perfect. You post the link, and the preview shows a grey square, the tab shows the framework's default icon, and the description reads "Welcome to my site." Nobody told the AI builder those things mattered, and it didn't ask.

This kit is the list of small assets a site needs on day one, with templates for the words. It works for pages made with v0, Lovable, Bolt, Cursor, Windsurf, Claude, ChatGPT, Gemini, Replit, GitHub Copilot, Framer AI, Google Stitch, Readdy, Aura.build, OpenAI Codex, or by hand.

## Contents

- [The one-liner](#the-one-liner)
- [Descriptions at three lengths](#descriptions-at-three-lengths)
- [Social preview image](#social-preview-image)
- [Favicons](#favicons)
- [Screenshots](#screenshots)
- [Alt text templates](#alt-text-templates)
- [Test the preview](#test-the-preview)
- [Folder layout](#folder-layout)
- [Prompt rules](#prompt-rules)
- [Other resources](#other-resources)
- [License](#license)

## The one-liner

One sentence, no adjectives you can't prove.

```text
[Product or site name] helps [who] to [do what] without [pain].
```

Test: read it to someone who has never heard of you. If they can repeat it back, it works.

## Descriptions at three lengths

| Length | Use | Template |
|---|---|---|
| Short (about 60 characters) | Browser title, link text | `[Name]: [what it is]` |
| Medium (about 150 characters) | Meta description, social bios | `[What it is] for [who]. [One concrete benefit].` |
| Long (a short paragraph) | About section, directory listings | The problem, what you do, who it's for, how to start |

Write the long one first and cut down. Keep the facts identical across all three.

## Social preview image

| Where | Size commonly recommended |
|---|---|
| Open Graph / most link previews | 1200 x 630 px |
| GitHub repository social preview | 1280 x 640 px |

Checklist:

- [ ] Text is large enough to read at thumbnail size
- [ ] Key content is away from the edges (some platforms crop)
- [ ] Contrast is strong
- [ ] File is reasonably small and uses an absolute URL in `og:image`
- [ ] It says what the site is, not only the logo

## Favicons

- [ ] An SVG or a clear PNG for browser tabs
- [ ] A 180 x 180 px PNG for Apple touch icons
- [ ] Larger PNGs referenced in a web app manifest if you use one
- [ ] The framework's default icon is gone
- [ ] It's readable at 16 x 16

## Screenshots

- [ ] Take them at a consistent width, with no personal data or test content
- [ ] Use real content, not lorem ipsum
- [ ] Include a phone-sized shot
- [ ] Crop to the one idea each image shows
- [ ] Write alt text (below)

## Alt text templates

| Image | Pattern |
|---|---|
| Screenshot of a feature | "Screenshot of [feature] showing [what is visible]" |
| Photo of work | "[What it is], made by [who], [one distinguishing detail]" |
| Logo | "[Name] logo" |
| Decorative | Empty alt: `alt=""` |

## Test the preview

1. Paste the live URL into a private chat or a post draft.
2. Check title, description and image.
3. If it looks wrong, clear the platform's cached preview using its debugger tool, if it has one.
4. Open the tab on a phone and look at the icon and title.

## Folder layout

```text
launch/
  oneliner.md
  descriptions.md
  og-1200x630.png
  favicon.svg
  apple-touch-icon-180.png
  screenshots/
  alt-text.md
```

## Prompt rules

```text
Launch assets: set a unique <title> and meta description from descriptions.md.
Add Open Graph and Twitter card tags using the og image path I give you (absolute URL).
Add the favicon files I supply and remove any default icons.
Use the alt text from alt-text.md. Don't invent taglines, awards, numbers or testimonials.
List every file path you referenced so I can check they exist.
```

## Other resources

If you'd rather start from finished layouts, [VibUI](https://vibui.dev) is the library I work on. It has 2,852 website prompt templates (775 pages, 1,100 sections, 817 components, 160 animated backgrounds), and about 1,000 include source code. Payments are one-time with no auto-renewal: $48 quarterly, $99 yearly, or $179 lifetime (listed down from $384). The yearly and lifetime plans also include 2,407 AI video prompts. There are 60 free samples, and a free account can copy 2 prompts.

## License

CC0 1.0 Universal. To the extent possible under law, the author has waived all copyright and related rights to this work.
