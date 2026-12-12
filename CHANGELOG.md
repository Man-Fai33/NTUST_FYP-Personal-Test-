# Changelog

## 2026-12-12

Security dependency updates inside the current major versions. Patch versions were bumped where a package version field already existed.

### Package versions

- `back_end` 1.0.0 → 1.0.1
- `front_end` 0.0.1 → 0.0.2
- `rfront-end` 0.1.0 → 0.1.1
- `vue-project` 0.0.0 → 0.0.1
- `phplaravelbackend` has no version field

### JavaScript

- `back_end`: express 4.18.2 → 4.22.3, cookie-parser 1.4.6 → 1.4.7, morgan 1.10.0 → 1.12.1. Transitive fixes include proxy-addr 2.0.7 → 2.0.8, body-parser 1.20.9, path-to-regexp 0.1.13, and qs 6.16.3. `npm audit` reports 0 vulnerabilities.
- `front_end`: react-native 0.72.0 → 0.72.17, @babel/core 7.29.19, @babel/preset-env 7.29.17, @babel/runtime 7.29.19. Critical advisories in @babel/traverse, cross-spawn, fast-xml-parser, and shell-quote are resolved inside the 0.72 line.
- `vue-project`: axios 1.4.0 → 1.22.0, vue 3.3.4 → 3.5.47, vite 4.3.9 → 4.5.14, form-data 4.0.0 → 4.0.7.
- `phplaravelbackend` (assets): axios 1.4.0 → 1.22.0, vue 3.3.4 → 3.5.47, vite 4.3.9 → 4.5.14, form-data 4.0.0 → 4.0.7.
- `rfront-end`: react-router and react-router-dom 6.14.2 → 6.30.6. Transitive express 4.18.2 → 4.22.3, form-data 3.0.1 → 3.0.6, proxy-addr 2.0.7 → 2.0.8. `react-scripts` stays at 5.0.1.

`jsonwebtoken` and `mongoose` are not dependencies of any package in this repository.

### PHP

- laravel/framework v10.13.5 → v10.50.5 (constraint `^10.50.4`, still 10.x)
- guzzlehttp/guzzle 7.7.0 → 7.18.0
- guzzlehttp/psr7 2.5.0 → 2.13.7
- league/commonmark 2.4.0 → 2.10.12
- league/flysystem 3.15.1 → 3.36.0
- nesbot/carbon 2.67.0 → 2.73.0
- phpunit/phpunit 10.2.2 → 10.5.67
- psy/psysh v0.11.18 → v0.11.23
- symfony/http-foundation v6.3.0 → v6.4.51
- symfony/http-kernel v6.3.0 → v6.4.52
- symfony/mailer v6.3.0 → v6.4.51
- symfony/mime v6.3.0 → v6.4.51
- symfony/polyfill-intl-idn v1.27.0 → v1.43.0
- symfony/process v6.3.0 → v6.4.49
- symfony/routing v6.3.0 → v6.4.51
- symfony/yaml v6.3.0 → v6.4.51

### Still unfixed

- `react-scripts` 5.0.1 has no patched release. `rfront-end` still has 1 critical (`websocket-driver`) and 14 high advisories that `npm audit` can clear only by replacing `react-scripts` (the suggested target is `react-scripts@0.0.0`).
- `react-router` 6.30.6 is the newest 6.x release. Remaining high advisories are fixed only in a later major (`react-router@8.5.4` per the audit).
- `vite` 4.5.14 is the newest 4.x release. `vue-project` and `phplaravelbackend` still report the Vite advisory (and its esbuild advisory). The audit's fixed release is Vite 8.4.2, outside the current major. `laravel-vite-plugin` 0.7 and `@vitejs/plugin-vue` 4 only support Vite 4.
- `front_end` `image-size` 1.2.1 remains high. Metro 0.76 allows `^1.0.2`, and the patched release is 2.x. Clearing it requires `react-native` 0.89.0, outside the 0.72 line. 45 moderate advisories in that tree also need that major move or a new major of Jest/ESLint.
- `laravel/framework` v10.50.5 fixes the 10.x advisories, including the critical token-guard bypass fixed in 10.50.4. `composer audit` still reports 35 framework advisories whose patched releases are on 12.x or 13.x, including three high severity issues (numeric-validation denial of service, crafted JSON-body denial of service, and CRLF injection in the default email rule).
- `nesbot/carbon` 2.73.0 is the newest 2.x release Laravel 10 accepts (`^2.67`). Two medium advisories are fixed only in Carbon 3.15.2+.
