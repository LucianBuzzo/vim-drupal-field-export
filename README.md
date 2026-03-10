# README #
This plugin pretty-prints PHP code for programmatically creating fields and field instances, for use with a site deployment module in a function implementing hook_update_N.

## Requirements ##
The module requires that you have drush installed and are executing the function within a drupal installation directory.
Installation has only been tested using [pathogen](https://github.com/tpope/vim-pathogen).

## Installation ##
To install this plugin with pathogen, run the following in a terminal:


```
#!shell

cd ~/.vim/bundle
git clone https://github.com/LucianBuzzo/vim-drupal-field-export.git
```

## Usage ##
In normal mode, place the cursor over the machine name of a Drupal field and execute the command `:call DrupalExportField()`, this will replace the machine name with valid php export code.