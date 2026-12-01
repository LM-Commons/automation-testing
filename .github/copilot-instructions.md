# Copilot Instructions

## Repository layout

- `src/` contains the PHP library. Composer maps `Automation\` to this directory.
- `test/` contains PHPUnit tests. Composer maps `AutomationTest\` to this directory.
- `docs/` is a separate Docusaurus 3 site with its own `package.json` and Yarn lockfile.
- `.github/workflows/` separates PHP CI from docs CI and GitHub Pages deployment.

The PHP and documentation workstreams are independent: PHP changes do not require building `docs/`, and docs changes do not affect the PHPUnit suite.

## PHP setup and commands

Use PHP 8.3-8.5 (Composer's platform is pinned to PHP 8.3.99). Install dependencies with:

```powershell
composer install
```

Run the PHP checks:

```powershell
composer test
composer cs-check
composer static-analysis
composer check
```

`composer check` runs coding-style validation and the PHPUnit suite.

Run one test file or method:

```powershell
vendor\bin\phpunit.bat test\AutoTest.php
vendor\bin\phpunit.bat --filter testConstructor test\AutoTest.php
```

PHPUnit bootstraps `vendor/autoload.php`, discovers tests in `test/`, and includes `src/` as source.

Coverage commands are available as `composer test-coverage` and `composer test-coverage-html`. Use `composer cs-fix` for automatic coding-standard fixes.

## Docusaurus commands

Run docs commands from `docs/`:

```powershell
cd docs
yarn install --frozen-lockfile
yarn start
yarn build
```

Node.js 18 or newer is required; docs CI uses Node.js 22 and a frozen Yarn lockfile. `yarn build` is the docs validation used by pull-request CI.

## Key conventions

- PHP source and tests start with `declare(strict_types=1);`.
- Keep production classes in the `Automation` namespace and tests in `AutomationTest`; add production code under `src/` and PHPUnit coverage under `test/`.
- PHP uses the Laminas Coding Standard configured in `phpcs.xml`. Existing classes and PHPUnit test classes are `final`, and public methods have explicit types.
- Psalm runs at error level 1 on `src/` and `test/`, with its PHPUnit plugin enabled.
- Docusaurus configuration and sidebar JavaScript use JSDoc type annotations with `// @ts-check`; preserve this pattern when editing those files.
- Generated `vendor/`, `build/`, `.phpunit.cache/`, and `.phpcs-cache/` content is ignored.
