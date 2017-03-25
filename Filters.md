# Filters

###### "tcc_register_post_{$this->type}"

Applied immediately before the post type is registered.  Single parameter is the array that will be passed as the second argument to [register_post_type()](http://codex.wordpress.org/Function_Reference/register_post_type).

######  apply_filters( "tcc_post_labels_{$this->type}", $labels );

Applied when returning from the post_type_labels method.  The labels can also be filtered via the above register post filter.

######  apply_filters( 'tcc_post_type_messages', $messages );

Controls the admin notices messages that WordPress displays for the CPT.

######  apply_filters( "tcc_register_taxonomy_$tax", $taxargs, $args );

Applied immediately before registering a taxonomy.  Filters the array passed as the third parameter to [`register_taxonomy`](https://developer.wordpress.org/reference/functions/register_taxonomy/).  Second parameter is the array passed to the internal method `taxonomy_registration`.

######  apply_filters( "tcc_{$this->type}_{$tax}_labels", $labels );

Applied when adding the label array to the `$taxargs` array.  Happens before the register taxonomy filter.

###### "tcc_assign_template_{$this->type}"

Applied at end of assign_template() method.  Single parameter is the template being returned to WordPress.  Don't use this filter.  The template code is scheduled to be re-written.

######  apply_filters( "{$this->type}_add_roles",    array( 'contributor', 'author', 'editor', 'administrator' ) );
######  apply_filters( "{$this->type}_author_roles", array( 'author', 'editor', 'administrator' ) );
######  apply_filters( "{$this->type}_editor_roles", array( 'author', 'editor', 'administrator' ) );

These three filter determine what roles get custom capabilities assigned.  Only occurs if map_meta_caps is set to true.