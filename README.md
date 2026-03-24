# fice

A browser-based letter generator for telling your airline to take a position on ICE agents performing TSA security functions at airports.

**[→ Use it live](https://bzellman.github.io/fice)**

## What it does

Generates a customizable complaint letter you can copy and paste to any major U.S. airline. Users can configure:

- **Airline** — 12 major carriers + custom "Other" option
- **Booking status** — upcoming bookings, considering canceling, already canceled, won't book
- **Corporate travel influence** — checkbox that adds business impact language
- **Tone** — concerned → dissatisfied → angry → furious
- **Length** — short, standard, or detailed

Includes verified feedback/complaint form links for 10 airlines plus the DOT consumer complaint portal.

## Deploy

It's a single `index.html`. No build step. React + Babel loaded from CDN.

```bash
git clone git@github.com:bzellman/fice.git
# enable GitHub Pages: Settings → Pages → main branch / root
```

## Privacy

Zero data collection. Everything runs client-side in the browser. Nothing is sent anywhere.

## License

[MIT](LICENSE)

## Share freely

The point is volume. Share the link, fork it, whatever. Public pressure works.
