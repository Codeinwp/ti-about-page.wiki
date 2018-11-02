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

Check the **aliases.yaml** file of the theme for the deploy task. If a deploy task is defined in this file, then add the following line:
`addtextdomain:composerDeps`
The file should look like this:
```
deploy:
  - 'addtextdomain:composerDeps'
  - 'generate'
```

## 3. Defining parameters and content for the About page.

Create a function within the theme you are working that is called at **init** hook. Inside the function define a config array and pass it to the TI_About_Page class.

```
add_action( 'init', 'do_about_page' );
function do_about_page() {
  $config = array();
  if ( class_exists( 'TI_About_Page' ) ) {
    TI_About_Page::init( $config );
  }
}
```

As an example of how the config array should look like, you can check Hestia or [Neve](https://github.com/Codeinwp/neve/blob/master/inc/core/admin.php#L28).

### 3.1 Welcome Notice

By not declaring a **welcome_notice** key in the config array, the notice will be disabled.

Parameters:
* **type**(mandatory): 
* * default (it will display the welcome notice with the default text)
        
* * custom (it will require a callback function where you define the notice content)
* **notice_class**(optional): as this notice is using style from WordPress core, like other notices in the Dashboard, a colored left border can be added to the notice. You can use class: updated, error for example.
* **dismiss_option**(optional): both default and custom notice can be dismissed by clicking the closing icon on the top right corner of the notice. This value is stored in the database as a flag that the notice will not appear again. Dismissing the notice depends on the WordPress user. We recommend to choose a unique value using the theme name like neve_notice_dismissed. Otherwise a default value will be added, but this page is used in more than one theme. So if you don't change the default value, by dismissing the notice in a theme, can dismiss it in other theme too. For example, Hestia, Neve and Zelle, each of them have their own unique value.
* **render_callback**(mandatory in case of custom notice): the name of the render function in case you want to use a custom notice. This render function should display the notice content.

**Default Notice example**

```
$config = array(
	'welcome_notice'      => array(
		'type'           => 'default',
		'notice_class'   => 'updated',
		'dismiss_option' => 'hestia_notice_dismissed',
	)
);
```

**Custom Notice exmaple**

```
$config = array(
	'welcome_notice'      => array(
		'type'            => 'custom',
		'notice_class'    => 'updated',
		'dismiss_option'  => 'neve_notice_dismissed',
		'render_callback' => array( $this, 'welcome_notice_content' ),
	)
);

function welcome_notice_content() {
	echo '<h1>' . esc_html__( 'Welcome to neve', 'neve' ) . '</h1>';
}
```

### 3.2 Custom tabs

Custom tabs can be defined by declaring a key called **custom_tabs** in the config array. Each tab should have a title and a render function. 

```
$config = array(
	'custom_tabs'         => array(
		'free_pro' => array(
			'title'           => __( 'Free vs PRO', 'hestia-pro' ),
			'render_callback' => array( $this, 'free_pro_render' ),
		),
	),
);

function free_pro_render() {
	echo '<h1>' . esc_html__( 'Free vs Pro', 'hestia-pro' ) . '</h1>';
}
```

If you need more information about this, ask Stefan Cotitosu or Andrei Baicus.