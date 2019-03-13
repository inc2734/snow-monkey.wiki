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