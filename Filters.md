# Filters

##### "tcc_register_post_{$this->type}"

Applied immediately before the post type is registered.  Single parameter is the array that will be passed as the second argument to [register_post_type()](http://codex.wordpress.org/Function_Reference/register_post_type).

#####  "tcc_post_labels_{$this->type}"

Applied when returning from the post_type_labels method.  The labels can also be filtered via the above register post filter.  Use the translated text filter (described below) by preference if possible.

#####  'tcc_post_type_messages'

Controls the admin notices messages that WordPress displays for the CPT.

#####  "tcc_register_taxonomy_$tax", $taxargs, $args

Applied immediately before registering a taxonomy.  Filters the array passed as the third parameter to [`register_taxonomy`](https://developer.wordpress.org/reference/functions/register_taxonomy/).  Second parameter is the array that was passed to the internal method `taxonomy_registration`.

#####  "tcc_{$this->type}_{$tax}_labels"

Applied when adding the label array to the `$taxargs` array.  Happens before the register taxonomy filter.  Use the translated text filter (described below) by preference if possible.

#####  "tcc_translated_text_{$this->type}"

Applied whenever text strings are generated.  If you need to change any labels, this is the place to do it.

##### "tcc_assign_template_{$this->type}"

Applied at end of assign_template() method.  Single parameter is the template being returned to WordPress.  Don't use this filter.  The template code is scheduled to be re-written.