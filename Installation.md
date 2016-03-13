## Download the Phar file

The recommended way to download the Drupal VM Generator is by getting the phar file by executing the following commands in your Terminal:

```sh
# Get the latest version of the project.
curl -s https://www.drupalvmgenerator.com/download -L -o drupalvm-generate.phar

# Or if you don't have curl installed.
php -r "readfile('https://www.drupalvmgenerator.com/download');" > drupalvm-generate.phar

# Make it executable.
chmod +x drupalvm-generate.phar

# Move it somewhere where it’s accessible globally.
mv drupalvm-generate.phar /usr/local/bin/drupalvm-generate

`drupalvm-generate` should now be available.
```

## Download via Composer

You can download it from [Packagist](https://packagist.org/packages/opdavies/drupal-vm-config-generator) via Composer by running this command:

    composer global require opdavies/drupal-vm-config-generator:@stable

## Download via Git

For development purposes, you can clone the Git repository and set up the app as follows:

```sh
git clone https://github.com/opdavies/drupal-vm-generator
cd drupal-vm-generator
composer install
```

`bin/drupalvm-generate` should now be available.