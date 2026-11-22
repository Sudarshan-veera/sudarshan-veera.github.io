# Sudarshan V - portfolio site

The source of my portfolio, live at **https://sudarshan.is-a.dev**.

It is one static page, `index.html`, with the HTML, CSS and JavaScript all in the same file. There is no build step and no framework.

## What is on it

Objective, education, skills, internship, academic projects, notes, an engineering logbook, a lab bench, achievements and contact. Besides the text, there are small interactive demos: an anomaly detector, a ring oscillator, the robot, an NGAP byte explorer and a few more. There is also a terminal, a command palette and a light and dark theme.

## Files

| Path | What it is |
|---|---|
| `index.html` | the whole site |
| `images/` | photos and project images |
| `CNAME` | the custom domain for GitHub Pages |

## Run it locally

    git clone https://github.com/Sudarshan-veera/sudarshan-veera.github.io.git
    cd sudarshan-veera.github.io
    python3 -m http.server 8000

Then open http://localhost:8000.

## Deploy

GitHub Pages serves the repo as it is. Push to the default branch and the site updates in a minute or two.
