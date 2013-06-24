# Templating System

The template files of MyBookTable contain the markup and template structure for the front-end of your MyBookTable page. If you open these files you'll notice they all contain many hooks which will allow you to add / move content without having to edit the template files themselves. This method protects even further against any upgrade issues as the template files can be left completely untouched.

Alternatively, you can edit these files in an upgrade safe way through overrides. Simply copy it into a `mybooktable` directory within your theme, keeping the same file structure.

> **Example:**
>
> To overide the single book overview section, copy: `wp-content/plugins/mybooktable/templates/single-book/overview.php` to `wp-content/themes/YOURTHEME/mybooktable/single-book/overview.php`
>
> The copied file will then override the MyBookTable default template file. Do not edit these files within the core plugin itself as they are overwritten during the upgrade process and any customization will be lost.

The following template files can be found within the `/mybooktable/templates/` directory:

* **archive-book/**
	* **header/**
		* description.php
		* image.php
		* title.php
	* after.php
	* before.php
	* content.php
	* header.php
	* loop.php
	* no-results.php
* **excerpt-book/**
	* after.php
	* before.php
	* blurb.php
	* buybuttons.php
	* images.php
	* meta.php
	* price.php
	* series.php
	* socialmedia-badges.php
	* title.php
* **single-book/**
	* after.php
	* before.php
	* blurb.php
	* buybuttons.php
	* content.php
	* images.php
	* meta.php
	* overview.php
	* price.php
	* series.php
	* socialmedia-badges.php
	* socialmedia-bar.php
	* title.php
* archive-book.php
* excerpt-book.php
* single-book.php
* content-after.php
* content-before.php
* wrapper-end.php
* wrapper-start.php

These files contain the markup and template structure for the front-end of your MyBookTable pages. If you want to edit one of these templates simply copy it into a `mybooktable` directory within your theme, keeping the same file structure (see example above). The copied file will then override the MyBookTable default template file. Do not edit these files within the core plugin itself as they are overwritten during the upgrade process and any customization will be lost.

If you open these files you’ll notice they all contain many hooks which will allow you to add / move content without having to edit the template files themselves. This method protects even further against any upgrade issues as the template files can be left completely untouched.