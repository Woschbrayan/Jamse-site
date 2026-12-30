# Jamse Website

Institutional one-page website in Portuguese for Jamse Gestão e Tecnologias, a company in Curitiba that offers fleet, facilities and process management.

![Home page](docs/home.jpg)

## Stack

HTML, CSS and JavaScript with Bootstrap, jQuery and WOW.js, built on the Genz theme by AliThemes.

## Run it

```bash
git clone https://github.com/Woschbrayan/Jamse-site.git
cd Jamse-site
python3 -m http.server 8000
```

Open http://localhost:8000.

## Structure

| Path | Contents |
|---|---|
| `index.html` | The page |
| `index-2.html` | Redirect that keeps the previous address working |
| `assets/` | Styles, scripts and pictures |

## Tests

```bash
node --test
```

The test checks that every local link, picture, script used by the pages exists. It needs Node.js 22 and no packages. CI runs it on every pull request.

## Limitations

The theme stylesheet mentions pictures of components that this page does not use, so the test does not check stylesheets.
