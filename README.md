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
- **Theme:** [Civic](./themes/civic)
- **Content format:** Markdown
- **Templates:** Go HTML templates
- **Analytics:** Google Analytics

## Repository Structure

```text
.
├── archetypes/       # Templates for new Hugo content
├── content/          # Site pages and news articles
├── static/           # Images, PDFs, CSS, JavaScript, and other assets
├── themes/civic/     # Reusable site theme and news archetype
├── public/           # Generated static website
├── hugo.toml         # Hugo configuration
└── README.md
```

## Local Development

### Prerequisites

Install [Hugo](https://gohugo.io/installation/) and ensure the `hugo` command is available in your terminal.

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

### Post a news update

From the project directory, create a draft (replace the year and name with your own):

```shell
hugo new content/news/2026/council-meeting.md
```

Open the new file and edit the title, date, and text below the `+++` lines. The date is the publication date; include the meeting or event date in the text. For a notice, change `categories = ["news"]` to `categories = ["notice"]` if appropriate. New updates start as drafts, so they will not appear on the published site.

To attach a PDF, put it in `static/pdf/` and add a Markdown link to the update, for example:

```markdown
[Read the meeting notice](/pdf/meeting-notice.pdf)
```

PDF links open in the visitor's browser or PDF app; no shortcode or embedded viewer is required. Include important information in the update itself as well, so it remains readable without opening the PDF.

Preview drafts with `hugo server --buildDrafts`. When the update is ready, change `draft = true` to `draft = false`, build the site, and deploy as described below. Published updates appear automatically on the homepage and News page, newest first. Existing posts and their URLs do not need to be changed.

## Deployment

Deploy the generated website to the configured static hosting or CDN provider as an ordinary static site. Hugo does not remove obsolete files from an existing output directory, so use a new empty destination when publishing this theme migration; an old `public/` directory may still contain assets from the previous themes.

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
