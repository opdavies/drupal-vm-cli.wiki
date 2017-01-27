For general use, the supported installation method is via [Composer][0].

    composer global require opdavies/drupal-vm-cli:@stable

To update to the latest version:

    composer global update opdavies/drupal-vm-cli


For development purposes, you can download the project itself using `composer create-project`:

```
composer create-project opdavies/drupal-vm-cli:@dev drupal-vm-cli \
  --keep-vcs --prefer-dist
```

This will clone the latest development version from GitHub and also run `composer install` to download the dependencies.

## Drupal VM Compatibility

| Drupal VM Version | Drupal VM CLI Branch | Code Status |
| ----------------- | -------------------- | ----------- |
| 3.0.0 | master | <img src="https://travis-ci.org/opdavies/drupal-vm-cli.svg?branch=master"> |

[0]: https://getcomposer.org/