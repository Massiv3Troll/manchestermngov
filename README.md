# City of Manchester, MN Website

[![Hugo](https://img.shields.io/badge/Hugo-static%20site-FF4088?logo=hugo&logoColor=white)](https://gohugo.io/)
[![Website](https://img.shields.io/badge/Website-manchestermn.gov-blue)](https://manchestermn.gov/)

The official Hugo-powered website for the **City of Manchester, Minnesota**. It provides residents and visitors with city news, legislation, utility information, meeting notices, contact details, and public documents.

The site is generated as static files and deployed through a content delivery network, resulting in fast load times, strong reliability, low hosting costs, and simple updates.

## Highlights

- Responsive city website built with Hugo
- News, legislation, utilities, and contact sections
- Printable public documents and embedded PDF content
- Image carousel and reusable page components
- Static deployment with no application server required
- Google Analytics support

## Technology

- **Static site generator:** [Hugo](https://gohugo.io/)
- **Primary theme:** [Universal](./themes/universal)
- **PDF shortcode theme:** [Hugo Embed PDF Shortcode](./themes/hugo-embed-pdf-shortcode)
- **Content format:** Markdown and Hugo shortcodes
- **Templates:** Go HTML templates
- **Analytics:** Google Analytics

## Repository Structure

```text
.
├── archetypes/       # Templates for new Hugo content
├── content/          # Site pages and news articles
├── data/             # Data-driven site content
├── layouts/          # Project-specific templates and shortcodes
├── static/           # Images, PDFs, CSS, JavaScript, and other assets
├── themes/           # Installed Hugo themes
├── public/           # Generated static website
├── hugo.toml         # Hugo configuration
└── README.md
```

## Local Development

### Prerequisites

Install [Hugo](https://gohugo.io/installation/) and ensure the `hugo` command is available in your terminal.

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
- Store site-wide structured data in `data/`.
- Place permanent assets such as PDFs and images in `static/`.
- Use project-level templates in `layouts/` for custom markup or shortcodes.
- Keep theme files in `themes/` unchanged unless theme customizations are intentional.

## Deployment

The `public/` directory contains the generated website. Deploy it to the configured static hosting or CDN provider as an ordinary static site.

Before deployment:

1. Verify the production URL in `hugo.toml`.
2. Run `hugo --environment production`.
3. Review the generated output in `public/`.
4. Publish the contents of `public/` through the hosting provider.

## Configuration

Primary site settings are maintained in `hugo.toml`, including:

- Base URL and site title
- Navigation menu
- Contact information
- SEO defaults
- Theme settings
- Analytics configuration
- Footer and widget options

## Contributing

1. Create a focused branch for your change.
2. Update the relevant Markdown, template, configuration, or asset files.
3. Preview the site locally with `hugo server`.
4. Build the production site and verify the output before opening a pull request.
