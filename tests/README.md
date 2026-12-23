# Automated tests

These cover the API transport, webhook handler, realtime checkout-status feature
(the status REST endpoint, the shared order-status helper, the blocks-support
data contract, and the pure JS helpers behind the status modal). They
complement, rather than replace, the manual QA checklist in `../TESTING.md`.

Both suites deliberately need zero package installs.

## PHP (PHPUnit, no Composer)

```
bash tools/get-phpunit.sh 10.5   # downloads tools/phpunit.phar once (gitignored)
php tools/phpunit.phar           # or use the monorepo PHP SDK's vendor/bin/phpunit
```

`tests/bootstrap.php` stubs the small slice of WordPress/WooCommerce these
classes call (options, transients, `wc_get_order()`, REST classes, a fake
`WC_Order`, and the WooCommerce Blocks payment-method base class), with no
WordPress install and no database. Tests exercise the real plugin source under
`includes/`.

## JavaScript (Node's built-in test runner, no Jest)

```
node --test
```

Run from the plugin root; Node auto-discovers `tests/js/*.test.js`. Covers the
pure helpers in `assets/js/blocks/status-helpers.js` (state copy, failure-reason
mapping, URL parsing, and the `paymentMethodData` extraction).
