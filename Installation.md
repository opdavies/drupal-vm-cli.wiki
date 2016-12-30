For general use, the supported installation method is via [Composer][0].

    composer global require opdavies/drupal-vm-generator:@stable

To update to the latest version:

    composer global update opdavies/drupal-vm-generator


For development purposes, you can download the project itself using `composer create-project`:

```
composer create-project opdavies/drupal-vm-generator:@dev drupal-vm-generator \
  --keep-vcs --prefer-dist
```

This will clone the latest development version from GitHub and also run `composer install` to download the dependencies.

## Drupal VM Compatibility

| Drupal VM Version | Drupal VM Generator Branch | Code Status |
| ----------------- | -------------------------- | ----------- |
| 3.0.0 | master | <img src="https://travis-ci.org/opdavies/drupal-vm-generator.svg?branch=master"> |

[0]: https://getcomposer.org/