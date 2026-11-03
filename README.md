# Velpod website

Source for [www.velpod.dev](https://www.velpod.dev), the public website of Velpod Technologies Private Limited.

It's a static site built with plain HTML, CSS and JavaScript, so there are no dependencies or build step.

## Run locally

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deployment

GitHub Pages serves the site from the root of the `main` branch, so **anything pushed to `main` goes live**. Make changes on a branch and merge when they're ready.

The `CNAME` file sets the custom domain. Don't remove it.
