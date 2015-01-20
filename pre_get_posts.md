The following are examples of `pre_get_posts`

## JetPack Portfolio Module - Sorting Archives

```php
add_action( 'pre_get_posts', 'custom_jetpack_portfolio_archive' );
function custom_jetpack_portfolio_archive( $query ) {
	if ( !$query->is_main_query() || is_admin() ) return;
	if ( $query->is_post_type_archive( 'jetpack-portfolio' ) ) {
		$query->set( 'orderby', 'menu_order', 'title' );
		$query->set( 'order', 'ASC' );
	}
}
```