# AI for Social Media — companion site

Companion website for *AI for Social Media: Simple Workflows to Automate Your Posts, Save Hours Every Week, and Keep Your Human Voice* by James Fraasch.

Live at: https://aiforsocialmedia.github.io/

Built with Jekyll and hosted free on GitHub Pages. Every push to `main` republishes the site in about a minute.

## Where things live

| To change… | Edit |
| --- | --- |
| Amazon link, Kit sign-up link | `_config.yml` (`amazon_url`, `kit_form_url`) |
| Chapter list and tool links | `_data/chapters.yml` |
| Prompt library | `_data/prompts.yml` |
| 7-day plan | `_data/seven_day_plan.yml` |
| About page and bio | `about.md` |
| Colors and fonts | `assets/css/style.css` |
| Cover image | `assets/img/cover.jpg` |

## Preview locally (optional)

```bash
gem install bundler jekyll
jekyll serve
```

Then open http://localhost:4000/.

## Custom domain (later)

Add a `CNAME` file containing the domain, set `url` in `_config.yml` to the new domain, and point the domain's DNS at GitHub Pages.
