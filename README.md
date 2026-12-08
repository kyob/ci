# kyob/ci

Wspólne workflowy GitHub Actions dla moich repozytoriów.

## php.yml

Kontrole: `php -l`, PHPStan (config `phpstan.neon` w repo), php-cs-fixer PSR-12 (tylko raport).

Wtyczka LMS, plik `.github/workflows/ci.yml`:

```yaml
name: ci
on: [push, pull_request]
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  php:
    uses: kyob/ci/.github/workflows/php.yml@v1
    with:
      lms-core: true
```

Rdzeń LMS trafia do `../lms-core`, pakiety z `scan-packages` do `../scan-deps/vendor`. W `phpstan.neon` wskaż je w `scanDirectories`.

## node.yml

Kontrole: `npm ci`, `tsc --noEmit`, `npm run lint`, `npm run build`. Repo SHA-1 i SHA-256.

Plik `.github/workflows/ci.yml`:

```yaml
name: ci
on: [push, pull_request]
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  node:
    uses: kyob/ci/.github/workflows/node.yml@v1
```

Wejścia: `node-version` (domyślnie 22), `working-directory` (domyślnie `.`), `typecheck`, `build` (domyślnie true).
