# Repository Guidelines

## Project Structure

Drupal 11 is managed by `composer.json` and `composer.lock`, with `web/` as the public document root. Composer installs Drupal core in `web/core/`, third-party libraries in `vendor/`, and contributed extensions in the relevant `web/*/contrib/` directories. Add custom modules under `web/modules/custom/` and themes under `web/themes/custom/`. Keep CSS, JavaScript, and templates with their owning module or theme. Put project recipes in `recipes/` and local environment configuration in `.ddev/`.

## Local Development

- `ddev start` starts the local environment with PHP 8.4 and MariaDB 11.8. Open `https://d11.ddev.site`.
- `ddev composer install` installs the locked dependencies and scaffolds Drupal. Commit `composer.lock` with dependency changes.
- `ddev drush status` checks Drupal and its database connection. Run `ddev drush uli` for a one-time administrator login link.
- `ddev drush cache:rebuild` refreshes Drupal caches after changes to services, routes, or templates.

## Coding Style

Follow `.editorconfig` and Drupal coding standards. Use two spaces for indentation, UTF-8, and LF line endings. Composer files use four spaces. Use lowercase machine names with underscores, such as `site_tools`, and put PHP classes in the extension’s `src/` directory. Make upstream changes through Composer updates or documented patches.

## Testing

This checkout has no project-specific test suite or coverage threshold. Check changed PHP files with `ddev exec php -l path/to/file.php` and verify affected behavior in the local site. Add Drupal PHPUnit tests as `*Test.php` under the extension’s `tests/src/Unit`, `Kernel`, or `Functional` directory. Once PHPUnit is installed, use `ddev exec vendor/bin/phpunit -c web/core/phpunit.xml.dist <test-path>`. Use a separate database for database-backed tests. After changing JavaScript, run `npm test` from the owning package. There is no root `package.json`.

## Commits and Pull Requests

No Git history was available when this guide was written. Use short, imperative commit subjects. In each pull request, summarize the change, link the relevant issue, and list verification steps. Include screenshots for visible changes. Keep local settings, credentials, database dumps, and uploaded files out of commits.
