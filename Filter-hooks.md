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