# SCOR Working Group 168 Website

## ABOUT

This repository contains code for the 4D-BGC Working Group website (4d-bgc.github.io).

## Local preview and build

The site uses Jekyll, including a shared Liquid include for the copyright year. Install Ruby supported by the `github-pages` gem, then install the gem:

```sh
gem install github-pages
```

Start a local preview with:

```sh
jekyll serve
```

Open <http://127.0.0.1:4000>. To build the site without starting a server, run `jekyll build`; the generated site is written to `_site/`.

The **Jekyll build** GitHub Actions workflow builds the site on pushes and pull requests and checks that all page footers render the same copyright year.

Each successful workflow run also uploads the rendered site as the `jekyll-site` artifact for 14 days. Download it from the run's **Artifacts** section, extract it, then serve the extracted directory locally:

```sh
python3 -m http.server 8000
```

Run that command from the extracted site directory and open <http://127.0.0.1:8000>.

## Updating the publications list

Add one record per citation to `_data/publications.yml` with its publication `year`, an alphabetical `sort_key` based on the first author's surname, the formatted `citation`, and its DOI. Jekyll groups records by year in descending order, sorts citations by `sort_key`, and only renders headings for years with records.
