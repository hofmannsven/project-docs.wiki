There are different filters available to add content:

## Usage

You can add the filter to your plugin or themes `functions.php` like this:

**Adding the title:**

    add_filter( 'docs_title', 'add_docs_title' );
    function add_docs_title() {
      $docs_title = 'Custom Docs Title';
      return $docs_title;
    }

**Adding the content:**

    add_filter( 'docs_content', 'add_docs_content' );
    function add_docs_content() {
      $docs_content = 'Custom Docs Content';
      return $docs_content;
    }

**Adding quick links:**

    add_filter( 'docs_nav', 'add_docs_nav' );
    function add_docs_nav() {
      $docs_nav = array(
        // slug => name
        '#list-item' => 'Custom List Item'
      );
      return $docs_nav;
    }