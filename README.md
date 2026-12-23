# 0cean for sellers

One static page for sellers: what 0cean is and a button to open a shop at [get0cean.com/sell/start](https://get0cean.com/sell/start). The label `m` of the page's address goes on with its reader: `/?m=abc` opens `get0cean.com/sell/start?m=abc`.

A store's owner's short link from a letter, `/c/<code>` on any of the page's domains, is the page of a shop that is ready, with a button "Open your shop" on to `get0cean.com/c/<code>` and its `?m=`, and from there to the store's page on 0cean. A page and not a redirect: mail scanners follow redirects, and the letter's own site is all they find. Every address of the site is the page, answered 200 (`catchall_document` in `.do/app.yaml`).

`/ai` is a page of its own for the letters to brands since 23 December 2026 (`public/ai/index.html`, the CEO's): its button opens [get0cean.com/sell/ai](https://get0cean.com/sell/ai), with the same label `m`.

`/amazon` is a page of its own for the letters to Amazon sellers, which go out on 28 December 2026 at the earliest (`public/amazon/index.html`, the CEO's, Trello №186): its button opens [get0cean.com/sell/ai](https://get0cean.com/sell/ai) too, with the same label `m`. It quotes amazon.com/robots.txt as it was on 23 December 2026.

The page is `public/index.html`. It loads nothing from anywhere else. The typeface is Geist, under the SIL Open Font License (`public/OFL.txt`).

7BE Inc., 2055 Limestone Rd Ste 200-C, Wilmington, DE 19808, USA
