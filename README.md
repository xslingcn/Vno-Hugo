

# Vno - Hugo
![VnoHugo](https://github.com/xslingcn/vno-hugo/blob/main/images/screenshot.webp?raw=true)
![posts](https://github.com/xslingcn/vno-hugo/blob/main/images/posts.webp?raw=true)
![dark_1](https://github.com/xslingcn/vno-hugo/blob/main/images/dark_1.webp?raw=true)
![dark_2](https://github.com/xslingcn/vno-hugo/blob/main/images/dark_2.webp?raw=true)

Vno Hugo is a simple, responsive theme for [Hugo](https://gohugo.io/), it's a port of [onevcat](https://github.com/onevcat)'s [Vno - Jekyll](https://github.com/onevcat/vno-jekyll).

See demo [here](https://vno-hugo.netlify.app/).

## Installation
Inside the folder of your Hugo site run:
```bash
git submodule add https://github.com/xslingcn/vno-hugo.git themes/vno-hugo
```
Copy everything in the `exampleSite` folder to the root of your hugo site, then run `hugo serve`. Your site with `Vno Hugo` enabled should be accessible in http://localhost:1313/.

For more information about Hugo, please visit [Hugo's site](https://gohugo.io).

## Configuration

All configuration could be done in `config.toml`. Everything in the config file should be self-explanatory.

If you want to enable MathJax support, set `math` param in the front matter to `true`.

## Background image and avatar

You could replace the background and avatar image in `static/images` folder to change them.
## Licence
Great thanks to [onvcat](https://github.com/onevcat) who made such a great theme. Vno Hugo is followed with Vno Jekyll/Uno and be licensed as [Creative Commons Attribution 4.0 International](http://creativecommons.org/licenses/by/4.0/). See the link for more information.
