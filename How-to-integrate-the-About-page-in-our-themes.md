## 1. Adding the About page in the theme.

In order to have the About page repository in the theme folder, make sure that you add the following lines in **composer.json** file of the theme.

```
  "require": {
    "codeinwp/ti-about-page": "master"
  },
  "autoload": {
    "files": [
      "vendor/codeinwp/ti-about-page/load.php"
    ]
  }
```

If a chunk of code looking similar with the above one is already in the theme for the ThemeIsle SDK, just add the lines for the About Page. On some themes, the **composer.json** files should look like this:

```
  "require": {
    "codeinwp/themeisle-sdk": "master",
    "codeinwp/ti-about-page": "master"
  },
  "autoload": {
    "files": [
      "vendor/codeinwp/themeisle-sdk/load.php",
      "vendor/codeinwp/ti-about-page/load.php"
    ]
  }
```

## 2. Translate strings used in About page with the theme textdomain.

Add in the **aliases.yaml** file of the theme, under the deploy task, the following line:
`addtextdomain:composerDeps`
The file should look like this:
```
deploy:
  - 'addtextdomain:composerDeps'
  - 'generate'
```

## 3. Defining parameters and content for the About page.

