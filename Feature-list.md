# Welcome to the wordpress-essentials wiki! 

List of settings available in the plugin.

* Security
   * define('DISALLOW_FILE_MODS', true);
   * define('DISALLOW_FILE_EDIT', true);
   * Disable XML-RPC
   * define( 'FORCE_SSL_LOGIN', true );
   * define( 'FORCE_SSL_ADMIN', true );
   * define( 'WP_AUTO_UPDATE_CORE', false ); // Only disable core updates
   * define( 'WP_AUTO_UPDATE_CORE', 'minor' ); // Only enable minor core updates

* Performance
  * define( 'WP_POST_REVISIONS', 15 );
  * Disable Cron (Before turning to system cron)
  * WP_CRON_LOCK_TIMEOUT
  * define( 'EMPTY_TRASH_DAYS', 30 ); // Number of days to wait before emptying the trash
  * define( 'MEDIA_TRASH', false ); // Whether to allow media items to use the trash functionality.

* DEVELOPMENT
  * define( 'WP_DEBUG', true );
  * define( 'WP_DEBUG_LOG', true );
  * define( 'WP_DEBUG_DISPLAY', true );
  * define( 'WP_LOCAL_DEV', true ); // Magic switch for local dev

* Custom Funtionality (With toggle functionality having domain name.)
  * Allow certain Roles to see access wp-admin area and admin bar
  * Add GTM
  * Add Google Analytics
  * 

> Resouce : https://gist.github.com/MikeNGarrett/e20d77ca8ba4ae62adf5 
