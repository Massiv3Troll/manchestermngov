# City of Manchester, MN Website

[![Hugo](https://img.shields.io/badge/Hugo-static%20site-FF4088?logo=hugo&logoColor=white)](https://gohugo.io/)
[![Website](https://img.shields.io/badge/Website-manchestermn.gov-blue)](https://manchestermn.gov/)

The official Hugo-powered website for the **City of Manchester, Minnesota**. It provides residents and visitors with city news, legislation, utility information, meeting notices, contact details, and public documents.

The site is generated as static files and deployed through a content delivery network, resulting in fast load times, strong reliability, low hosting costs, and simple updates.

## Highlights

- Responsive city website built with Hugo
- News, legislation, utilities, and contact sections
- Direct links to printable public documents
- Reusable Civic theme with a configurable homepage
- Static deployment with no application server required
- Google Analytics support

## Technology

- **Static site generator:** [Hugo](https://gohugo.io/)
- **Theme:** [Civic](./themes/civic) (Git submodule pinned to v3.2.0)
- **Content format:** Markdown
- **Templates:** Go HTML templates
- **Analytics:** Google Analytics

## Repository Structure

```text
.
├── content/          # Site pages and news articles, grouped by year
├── static/           # Images, PDFs, CSS, JavaScript, and other assets
├── themes/civic/     # Reusable theme (Git submodule)
├── public/           # Generated static website
├── hugo.toml         # Hugo configuration
└── README.md
```

## Local Development

### Prerequisites

Install [Hugo](https://gohugo.io/installation/) 0.170.1 or later and ensure the `hugo` command is available in your terminal. Check the installed version with `hugo version`.

After cloning the site, initialize its theme submodule from the project directory:

```shell
git submodule update --init --recursive
```

Alternatively, clone with `git clone --recurse-submodules <repository-url>`.

### Start the development server

From the project directory, run:

```shell
hugo server
```

The site is normally available at `http://localhost:1313/`. The server watches for file changes and refreshes the page automatically.

To include draft content:

```shell
hugo server --buildDrafts
```

## Build the Website

Generate the production site into the `public/` directory:

```shell
hugo
```

To explicitly build with the configured production environment:

```shell
hugo --environment production
```

## Content Guidelines

- Add pages and articles under `content/` using Markdown.
- Place permanent assets such as PDFs and images in `static/`.
- Configure the homepage, navigation, and contact details in `hugo.toml`.
- The optional Civic meetings section is not used on this site; meeting notices remain in News.

### Create a news update

Run these commands from the site directory. Replace the year and name with the appropriate year and a unique, lowercase, hyphenated name:

```shell
cd ~/Projects/manchestermngov
git submodule update --init --recursive
hugo new content news/2027/march-council-meeting/index.md
```

This creates `content/news/2027/march-council-meeting/index.md` as a draft. The containing folder is a Hugo *page bundle*: keep files specific to this update, such as a meeting notice, in the same folder. The resulting page URL is `/news/2027/march-council-meeting/`; choose the folder name carefully because changing it later changes the URL.

Civic supplies the news archetype through the pinned theme submodule. New posts start as drafts, with the title derived from the folder name; add categories or tags in front matter when needed.

Open the new `index.md` and edit the front matter between the `+++` lines and the Markdown below it. For example:

```toml
+++
title = "March Council Meeting"
date = 2027-02-20T09:00:00-06:00
draft = true
categories = ["notice"]
+++
```

Write the notice below the closing `+++`. The `date` is the publication date shown on the site and used for sorting; put the meeting's actual date, time and location in the body. Use `categories = ["news"]` for a news update or `["notice"]` for a notice. A future publication date is not included in a normal build until that time.

#### Attach a PDF

Place the PDF in the post's folder next to `index.md`, using a simple filename such as `notice.pdf`. Link to it in the body with:

```markdown
[Read the meeting notice (PDF)](notice.pdf)
```

Hugo publishes the PDF with the page; no PDF shortcode is needed. Write essential information in the HTML post as well, and review the PDF for accessibility. Shared documents can instead go in `static/pdf/` and be linked as `/pdf/filename.pdf`, as older posts already do.

#### Preview and publish

```shell
hugo server --buildDrafts --buildFuture
```

Open the local URL printed by Hugo, check the homepage, News page, post, and any PDF links, then stop the server with `Ctrl+C`. `--buildFuture` shows scheduled future posts in the preview; omit it when you only need current drafts.

When ready, set `draft = false` and ensure the publication date is correct. To check the production build without overwriting `public/`, use a **new empty** output directory:

```shell
hugo --environment production --destination /tmp/manchester-news-review
```

Choose a different empty destination if that directory already exists. Confirm the post appears on the homepage (which shows the four newest updates), the News page, and at its own URL. A future-dated post will not appear in this normal build until its publication date. A static site must be rebuilt and redeployed after that time; Hugo does not publish scheduled posts automatically.

Review and commit the new post and its bundled files:

```shell
git status --short
git add content/news/2027/march-council-meeting
git commit -m "Add March council meeting notice"
git push origin master
```

Pushing the repository does not by itself guarantee the live website is updated. Follow the deployment steps below or verify that the configured hosting provider has completed its build and deployment.

### Manage existing updates

- List drafts with `hugo list drafts`; use `hugo list all` to inspect all content and publication dates. Run these commands from the site directory.
- Edit a published post's Markdown and its bundled files in place, preview and rebuild, then commit and deploy the changes. Avoid changing its folder name or existing `url` front matter; external links may depend on it.
- Existing posts under `content/news/2024/` and `content/news/2026/` are standalone Markdown files with explicit URLs. Continue editing them in place, including their links to shared PDFs in `static/pdf/`; no migration is required.
- To remove a post from future builds, set `draft = true` or remove its source, then rebuild and deploy. Remove the old generated page and attachments from the hosting destination as appropriate; Hugo does not automatically delete files from an existing output directory. Consider recordkeeping, accessibility, and existing links before removing public notices.

## Deployment

Deploy the generated website to the configured static hosting or CDN provider as an ordinary static site. Hugo does not remove obsolete files from an existing output directory, so use a new empty destination when publishing this theme migration; an old `public/` directory may still contain assets from the previous themes.

The live site uses Cloudflare Pages. In the Pages project, set the build environment variable `HUGO_VERSION` to `0.170.1` under **Settings > Variables and Secrets** for production and preview. Cloudflare's default Hugo version may be older than the Civic theme requires. Variable changes take effect on the next deployment; redeploy after changing them.

Before deployment:

1. Verify the production URL in `hugo.toml`.
2. Run `hugo --environment production --destination dist` with `dist/` as a new empty directory, or choose another new empty destination.
3. Review the generated output in that directory.
4. Publish the contents of that directory through the hosting provider, removing obsolete files from the hosted site as appropriate.

## Configuration

Primary site settings are maintained in `hugo.toml`, including:

- Base URL and site title
- Navigation menu
- Contact information
- Description and theme settings
- Analytics configuration
- Footer contact details

See the [Civic theme documentation](themes/civic/README.md) for reuse and configuration on another site.

The theme supports light and dark appearance, accent colors, optional social links and a bill-payment link. Add only URLs verified by the city. Contact-page photographs are configured in the `gallery` front matter; add image files to `static/img/` and follow the theme documentation to add more entries. Utility logos are hosted by their providers and may need updating if those providers move their image assets.

## Contributing

1. Create a focused branch for your change.
2. Update the relevant Markdown, template, configuration, or asset files.
3. Preview the site locally with `hugo server`.
4. Build the production site and verify the output before opening a pull request.
