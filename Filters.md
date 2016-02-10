# Filters

Has two filters:

###### "tcc_register_post_{$this->type}"

Applied immediately before the post type is registered.  Single parameter is the array that will be passed as the second argument to [register_post_type()](http://codex.wordpress.org/Function_Reference/register_post_type).

###### "tcc_assign_template_{$this->type}"

Applied at end of assign_template() method.  Single parameter is the template being returned to WordPress.