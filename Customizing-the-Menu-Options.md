With [v1.0.1](https://github.com/hofmannsven/project-docs/releases/tag/v1.0.1) there are filters available to customize `add_menu_page()`:

## Usage

You can add the filter to your plugin or themes `functions.php` like this:

**Adding a custom page title:**

    add_filter( 'docs_page_title', 'custom_docs_page_title' );
    function custom_docs_page_title() {
      $docs_page_title = __('Custom Docs', 'textdomain');
      return $docs_page_title;
    }

**Adding a custom menu title:**

    add_filter( 'docs_menu_title', 'custom_docs_menu_title' );
    function custom_docs_menu_title() {
      $docs_menu_title = __('Custom Docs', 'textdomain');
      return $docs_menu_title;
    }

**Adding a custom menu capability:**

    add_filter( 'docs_menu_capability', 'custom_docs_menu_capability' );
    function custom_docs_menu_capability() {
      $docs_menu_capability = 'manage_options';
      return $docs_menu_capability;
    }

**Adding a custom menu icon:**

    add_filter( 'docs_menu_icon', 'custom_docs_menu_icon' );
    function custom_docs_menu_icon() {
      $docs_menu_icon = 'dashicons-info';
      return $docs_menu_icon;
    }

**Adding a custom menu position:**

    add_filter( 'docs_menu_position', 'custom_docs_menu_position' );
    function custom_docs_menu_position() {
      $docs_menu_position = 99;
      return $docs_menu_position;
    }