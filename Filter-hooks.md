# Filter hooks

## snow_monkey_use_awesome_components

HTML コンポーネント挿入機能を有効化

```
add_filter( 'snow_monkey_use_awesome_components', '__return_true' );
```

## snow_monkey_display_contents_outline

投稿への目次の自動表示を有効化

```
add_filter( 'snow_monkey_display_contents_outline', '__return_true' );
```

## snow_monkey_display_child_pages

固定ページへの「このページの子ページ」の自動表示を有効化

```
add_filter( 'snow_monkey_display_child_pages', '__return_true' );
```

## snow_monkey_related_posts_args

関連記事のクエリをカスタマイズ

```
/**
 * @param array $args
 * @return array
 */
add_filter(
	'snow_monkey_related_posts_args',
	function( $args ) {
		return $args;
	}
);
```

## snow_monkey_member_post_active_post_types

Snow Monkey Member Postに適用される投稿タイプを設定
( Snow Monkey Member Post プラグイン用 )

```
/**
 * @param array $active_post_types 現在適用されている投稿タイプ配列
 * @return array 適用する投稿タイプ配列
 */
add_filter(
	'snow_monkey_member_post_active_post_types',
	function( $active_post_types ) {
		$active_post_types[] = 'news';	// newsと言うカスタム投稿タイプを加える場合
		return $active_post_types;
	}
);
```

--

# Filter hooks一覧

## snow_monkey_after_contents_inner
## snow_monkey_after_entry_content
## snow_monkey_append_contents
## snow_monkey_append_drawer_nav
## snow_monkey_append_footer
## snow_monkey_append_main
## snow_monkey_append_sidebar
## snow_monkey_before_contents_inner
## snow_monkey_before_entry_content
## snow_monkey_blocks_pro
## snow_monkey_breadcrumbs
## snow_monkey_child_pages_title
## snow_monkey_content_width
## snow_monkey_controller
## snow_monkey_copyright
## snow_monkey_design_skin_choices
## snow_monkey_entry_meta_items
## snow_monkey_entry_summary_title_num_words
## snow_monkey_get_template_part_ ( $args['slug'] )
## snow_monkey_get_template_part_args
## snow_monkey_google_adsense
## snow_monkey_is_output_page_header
## snow_monkey_is_output_page_header_title
## snow_monkey_layout
## snow_monkey_output_google_analytics
## snow_monkey_output_google_tag_manager
## snow_monkey_page_header_image_url
## snow_monkey_page_header_thumbnail_size
## snow_monkey_page_header_title
## snow_monkey_pre_page_header_image_url
## snow_monkey_prepend_body
## snow_monkey_prepend_contents
## snow_monkey_prepend_drawer_nav
## snow_monkey_prepend_footer
## snow_monkey_prepend_main
## snow_monkey_prepend_sidebar
## snow_monkey_prev_next_nav_title
## snow_monkey_recent_posts_widget_args
## snow_monkey_recent_posts_widget_args_ ( $widget_id )
## snow_monkey_sidebar
## snow_monkey_template_part_root
## snow_monkey_template_part_root_hierarchy
## snow_monkey_view
