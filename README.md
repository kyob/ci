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
