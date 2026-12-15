# LongBall Labs website

Static site for GitHub Pages. There is no build step: every page is plain HTML with inline CSS, and fonts load from Google Fonts.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `how-it-works.html` | How It Works |
| `results.html` | Results |
| `clients.html` | Clients |
| `media.html` | Media |
| `manufacturers.html` | For Manufacturers |
| `about.html` | About & Contact |

## Images still needed

These images were on the design canvas but could not be exported with the pages. Save each original into the `images/` folder with exactly this file name and it will appear on the site:

| File | Used for |
|---|---|
| `images/logo-longball-labs.png` | LongBall Labs logo (header and footer, every page) |
| `images/home-hero.jpg` | Home page top photo (MLB hitter with knob label inset) |
| `images/how-it-works-hero.jpg` | How It Works top photo (bat analysis rack) |
| `images/ball-flight.jpg` | Ball flight at the 400 ft wall (Home Results section and Results top photo) |
| `images/jace-peterson-world-series.jpg` | Results page: Jace Peterson, 2023 World Series |
| `images/christian-vazquez-world-series.jpg` | Results page: Christian Vazquez, 2022 World Series |
| `images/client-byron-buxton.jpg` | Clients page: Byron Buxton (with knob inset) |
| `images/client-jorge-polanco.jpg` | Clients page: Jorge Polanco (with knob inset) |
| `images/client-ty-france.jpg` | Clients page: Ty France (with knob inset) |
| `images/client-bobby-witt-jr.jpg` | Clients page: Bobby Witt Jr. (with knob inset) |
| `images/keenan-long.jpg` | About page: Keenan Long beside the bat rack |
| `images/logo-old-hickory.png` | Old Hickory logo (Home and For Manufacturers partner row) |
| `images/logo-dove-tail.png` | Dove Tail logo (Home and For Manufacturers partner row) |
| `images/logo-tucci.png` | Tucci logo (Home and For Manufacturers partner row) |

## Publishing

In the repository: Settings, then Pages, then "Deploy from a branch", branch `main`, folder `/ (root)`.

## Contact form

The "Request a Demo" form on the About page is layout only. GitHub Pages cannot process form submissions, so the form needs a form service (such as Formspree or Basin) connected before it sends anything.
