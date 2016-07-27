wp create user name craigiswayne@gmail.com --role=administrator
wp user update admin admin --role=administrator --user_pass=admin --display_name=Admin --first_name=Admin --user_email=craigiswayne@gmail.com --skip-plugins


Show All Users
wp user list --skip-plugins

Search and Replace
wp search-replace 'http://drum.co.za' 'http://local.drum.co.za' --skip-columns=guid

wp --skip-plugins;

wp --skip-plugins cache flush;


wp search-replace 'http://example.dev' 'http://example.com' --skip-columns=guid

wp search-replace 'foo' 'bar' wp_posts wp_postmeta wp_terms --dry-run

# Turn your production multisite database into a local dev database
wp search-replace --url=example.com example.com example.dev 'wp_*_options' wp_blogs

# Search/replace to a SQL file without transforming the database
wp search-replace foo bar --export=database.sql
