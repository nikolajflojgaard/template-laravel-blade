# Template: Laravel + Blade

Starter repo for **Laravel business websites and backend-led web projects** built with **Blade**.

This is the template for projects where the backend matters, forms should be handled server-side, and the frontend should stay simple, fast and maintainable.

## What this template is for

Use this when you are building:
- business websites with real backend handling
- websites with contact / lead / request flows
- admin-backed websites
- server-rendered projects
- business systems where you do not need SPA complexity

## What this template includes

- route baseline in `routes/web.php`
- Blade layout shell
- partials for header and footer
- starter pages for home, about and contact
- clean server-rendered structure
- starter metadata pattern in the layout

## Tech stack

- Laravel
- Blade
- server-rendered pages

## Project structure

```text
app/
  Http/
resources/
  views/
    layouts/
    partials/
    pages/
routes/
public/
```

## Pages included

### `/`
- business-site homepage baseline
- positioning copy
- CTA slot

### `/about`
- starter about page

### `/contact`
- starter contact page
- intended to be replaced with real Laravel form handling

## Important note

This repository is structured as a **real starter baseline**, but it is **not composer-bootstrapped from this machine**, because PHP / Composer were not available in the build environment used to prepare it.

That means:
- the architecture is correct
- the template direction is correct
- the Blade structure is useful
- but you still need to bootstrap the actual Laravel project environment on a PHP-capable machine

## Recommended next step

On a machine with PHP + Composer:

```bash
composer create-project laravel/laravel .
```

Then merge or adapt the structure from this template into the real project baseline.

## How to use this template

Before first real project commit, define:
- project name
- environment setup
- mail transport
- database needs
- deployment target
- form handling strategy

Then replace:
- layout metadata
- placeholder brand copy
- starter pages
- simple CTA placeholders

## SEO baseline

The layout is structured so SEO partials and metadata can live server-side in a sane way.

For real projects, add:
- page-specific title and description
- canonical URLs
- Open Graph metadata
- schema markup
- robots.txt and sitemap generation

## When to use this instead of React

Use this when the real value is in:
- forms
- backend logic
- admin handling
- classic web flows
- maintainability over frontend hype

## Opinionated rule

A lot of business websites should be this, not a React project pretending to be more sophisticated than it is.

---

**Template type:** Laravel business-site starter with Blade  
**Made for:** backend-led websites and server-rendered business flows
