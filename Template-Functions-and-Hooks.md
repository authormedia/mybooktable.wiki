## General Hooks

### mbt_template_folders
You can use this to add a custom folder that MyBookTable will look in when finding templates to render for your books.
> **Example:**
> ```
function yourtheme_add_template_folder($folders) {
    $folders[] = get_template_directory().'/mybooktable_templates/';
    return $folders;
}
add_filter('mbt_template_folders', 'yourtheme_add_template_folder');
```
> (Note: MyBookTable will already look in the current theme directory for a "mybooktable" folder when looking for templates.

### mbt_content_wrapper_start
This hook happens before a MyBookTable page when MyBookTable is not in Compatability Mode. It is used to render non-content parts of the theme such as the header.

### mbt_content_wrapper_end
This hook happens after a MyBookTable page when MyBookTable is not in Compatability Mode. It is used to render non-content parts of the theme such as the footer.

### Book Archive Hooks
mbt_book_archive_content  
mbt_before_book_archive  
mbt_before_book_archive  
mbt_after_book_archive  
mbt_after_book_archive  
mbt_book_archive_header  
mbt_book_archive_header_image  
mbt_book_archive_header_title  
mbt_book_archive_header_description  
mbt_book_archive_loop  
mbt_book_archive_no_results  
mbt_after_book_archive_loop  

### Single Book Hooks
mbt_single_book_content  
mbt_before_single_book  
mbt_before_single_book  
mbt_after_single_book  
mbt_after_single_book  
mbt_single_book_images  
mbt_single_book_title  
mbt_single_book_price  
mbt_single_book_meta  
mbt_single_book_blurb  
mbt_single_book_buybuttons  
mbt_single_book_overview  

### Book Excerpt Hooks
mbt_book_excerpt  
mbt_before_book_excerpt  
mbt_after_book_excerpt  
mbt_book_excerpt_images  
mbt_book_excerpt_title  
mbt_book_excerpt_price  
mbt_book_excerpt_meta  
mbt_book_excerpt_blurb  
mbt_book_excerpt_buybuttons  

### General Book Filters
mbt_get_book_image_src  
mbt_get_placeholder_image_src  
mbt_get_book_image  
mbt_get_book_price  
mbt_get_book_sample_url  
mbt_get_book_sample  
mbt_get_book_socialmedia_badges  
mbt_get_book_socialmedia_bar  
mbt_get_buybuttons  
mbt_read_more  
mbt_read_more_text  
mbt_get_book_blurb  
mbt_get_book_publisher  
mbt_get_book_publication_year  
mbt_get_book_series_list  
mbt_get_book_authors_list  
mbt_get_book_genres_list  
mbt_get_book_tags_list  
mbt_get_book_series_box  
mbt_book_series_box_title  
mbt_get_find_bookstore_box  
mbt_get_reviews_box  

### Book Archive Filters
mbt_get_book_archive_image  
mbt_get_book_archive_title  
mbt_get_book_archive_description  
mbt_book_archive_pagination_previous  
mbt_book_archive_pagination_next  
mbt_book_archive_pagination_delimiter  
mbt_book_archive_pagination_page  
mbt_get_book_archive_pagination  