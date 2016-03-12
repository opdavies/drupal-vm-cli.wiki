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
```