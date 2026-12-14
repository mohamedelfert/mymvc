# MyMVC

A small **hand-written PHP MVC framework** (no external framework) with a front controller, autoloading, templating, and multi-language support — plus a sample employees module built on top of it.

## What's included

- **Front controller** — `public/index.php` bootstraps the app, starts the session, and dispatches requests through `MYMVC\Lib\FrontController`.
- **Custom autoloader** and configuration under `app/config` and `app/lib`.
- **Template engine** — layout parts configured in `app/config/templateconfig.php`, rendered by `MYMVC\Lib\Template`.
- **Languages** — session-based language selection with translation files under `app/languages` and a dedicated language controller.
- **Base classes** — `AbstractController` and `AbstractModel` to extend for new modules.
- **Sample module** — employees controller/model/views, plus index and not-found pages.
- **Public assets** — CSS, JS, fonts, and images served from `public/` with an `.htaccess` rewrite setup.

## Project structure

```
app/
  config/       configuration and template config
  controllers/  abstract, index, employees, language, not-found
  languages/    translation files
  lib/          front controller, autoloader, template, languages
  models/       abstract model, employees model
  template/     layout templates
  views/        employees, index, not-found views
public/         entry point (index.php) and static assets
```

## Getting started

### Requirements

- PHP with a web server (Apache with `mod_rewrite`, or PHP's built-in server)
- MySQL (for the employees module)

### Installation

```bash
git clone https://github.com/mohamedelfert/mymvc.git
cd mymvc
```

Point your web server's document root at the `public/` directory, set your database settings in `app/config/config.php`, and open the site in your browser. For a quick local run:

```bash
php -S localhost:8000 -t public
```
