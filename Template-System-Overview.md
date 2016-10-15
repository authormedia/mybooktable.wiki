The template files of MyBookTable contain the markup and template structure for the front-end of your MyBookTable page. If you open these files you'll notice they all contain many hooks which will allow you to add / move content without having to edit the template files themselves. This method protects even further against any upgrade issues as the template files can be left completely untouched.

Alternatively, you can edit these files in an upgrade safe way through overrides. Simply copy it into a `mybooktable` directory within your theme, keeping the same file structure.

> **Example:**
>
> To overide the book archive header section, copy: `wp-content/plugins/mybooktable/templates/archive-book/header.php` to `wp-content/themes/YOURTHEME/mybooktable/archive-book/header.php`
>
> The copied file will then override the MyBookTable default template file. Do not edit these files within the core plugin itself as they are overwritten during the upgrade process and any customization will be lost.

If you open these files you’ll notice they all contain many hooks which will allow you to add / move content without having to edit the template files themselves. This method protects even further against any upgrade issues as the template files can be left completely untouched. You can learn more about the hooks and filters you can use to override MyBookTable content on the [Template Functions and Hooks](https://github.com/authormedia/mybooktable/wiki/Template-Functions-and-Hooks) page.