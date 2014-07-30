## Other Useful Functions

For advanced themes and usage, the following functions may prove useful.

### `get_post_thumbnail_id()`

> Function signature:

```php
MultiPostThumbnails::get_post_thumbnail_id(
    $post_type,
    $id,
    $post_id
)
```

Get the WordPress post ID of the thumbnail attachment.

* `$post_type` __required__: The post type of the post the thumbnail is set on.
* `$id` __required__: The id used to register the thumbnail.
* `$post_id` __required__: The post ID of the post the thumbnail is set on.

### `get_post_thumbnail_url()`

> Function signature:

```php
MultiPostThumbnails::get_post_thumbnail_url(
    $post_type,
    $id,
    $post_id = 0,
    $size = null
)
```

Get the URL of the thumbnail.

* `$post_type` __required__: The post type of the post the thumbnail is set on.
* `$id` __required__: The id used to register the thumbnail.
* `$post_id` *optional*: The post ID of the post the thumbnail is set on. 
  Defaults to the post ID of the currently queried object.
* `$size` *optional*: The size to use. Defaults to the original size.

### `get_the_post_thumbnail()`

> Function signature:

```php
MultiPostThumbnails::get_the_post_thumbnail(
    $post_type,
    $thumb_id,
    $post_id = null,
    $size = 'post-thumbnail',
    $attr = '' ,
    $link_to_original = false
)
```

Get the thumbnail but don't echo it. This uses the same arguments as 
`MultiPostThumbnails::the_post_thumbnail()` as detailed above.

### `has_post_thumbnail()`

> Function signature:

```php
MultiPostThumbnails::has_post_thumbnail(
    $post_type,
    $id,
    $post_id = null
)
```

Does the post have the specified thumbnail?

* `$post_type` __required__: The post type of the post the thumbnail is set on.
* `$id` __required__: The id used to register the thumbnail.
* `$post_id` *optional*: The post ID of the post the thumbnail is set on. 
  Defaults to the post ID of the currently queried object.
