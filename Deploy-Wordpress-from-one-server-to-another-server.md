- Deploy all the files to new server 
- Create a database in new server and import the `.sql` file
- Check the `wp-config.php` are updated with new database credentials and multisite setup paths 
and `.htaccess` file  RewriteBase are updated.

### `wp-config.php` for multisite:

```
/*MULTISITE*/
define('WP_ALLOW_MULTISITE', true);

define('MULTISITE', true);
define('SUBDOMAIN_INSTALL', false);
define('DOMAIN_CURRENT_SITE', '172.104.44.147'); // localhost  // yourdomain.com
define('PATH_CURRENT_SITE', '/'); /* /iagt/ */
define('SITE_ID_CURRENT_SITE', 1);
define('BLOG_ID_CURRENT_SITE', 1);

define('WP_HOME','http://172.104.44.147/');
define('WP_SITEURL','http://172.104.44.147/');

```


Once we have done with above steps.

Now update the sql tables from Old URL to New URL

Our DB prefix

- `iagt19_`posts - global
- `iagt19_2_`posts - singapore
- `iagt19_3_`posts - philiphines


### `Multisite DEV TO UAT`

```
UPDATE iagt19_blogs set domain=REPLACE(domain, 'localhost', '172.104.44.147');
UPDATE iagt19_site set domain=REPLACE(domain, 'localhost', '172.104.44.147');

UPDATE iagt19_blogs set path=REPLACE(path, '/iagt/', '/');
UPDATE iagt19_site set path=REPLACE(path, '/iagt/', '/');

UPDATE iagt19_sitemeta set meta_value=REPLACE(meta_value, 'http://localhost/iagt/', 'http://172.104.44.147/');
```

### Main site 

```
UPDATE iagt19_posts set post_content=REPLACE(post_content, 'http://localhost/iagt/', 'http://172.104.44.147/');
UPDATE iagt19_posts set guid=REPLACE(guid, 'http://localhost/iagt/', 'http://172.104.44.147/');
UPDATE iagt19_options set option_value=REPLACE(option_value, 'http://localhost/iagt', 'http://172.104.44.147');
UPDATE iagt19_postmeta set meta_value=REPLACE(meta_value, 'http://localhost/iagt/', 'http://172.104.44.147/');
```

### Singapore site
```
UPDATE iagt19_2_posts set post_content=REPLACE(post_content, 'http://localhost/iagt/', 'http://172.104.44.147/');
UPDATE iagt19_2_posts set guid=REPLACE(guid, 'http://localhost/iagt/', 'http://172.104.44.147/');
UPDATE iagt19_2_options set option_value=REPLACE(option_value, 'http://localhost/iagt', 'http://172.104.44.147');
UPDATE iagt19_2_postmeta set meta_value=REPLACE(meta_value, 'http://localhost/iagt/', 'http://172.104.44.147/');
```

### Philiphines site 
```
UPDATE iagt19_3_posts set post_content=REPLACE(post_content, 'http://localhost/iagt/', 'http://172.104.44.147/');
UPDATE iagt19_3_posts set guid=REPLACE(guid, 'http://localhost/iagt/', 'http://172.104.44.147/');
UPDATE iagt19_3_options set option_value=REPLACE(option_value, 'http://localhost/iagt', 'http://172.104.44.147');
UPDATE iagt19_3_postmeta set meta_value=REPLACE(meta_value, 'http://localhost/iagt/', 'http://172.104.44.147/');
```


### `Multisite UAT TO PROD`

```
UPDATE iagt19_blogs set domain=REPLACE(domain, '172.104.44.147', 'itsagirlthing.live');
UPDATE iagt19_site set domain=REPLACE(domain, '172.104.44.147', 'itsagirlthing.live');

UPDATE iagt19_blogs set path=REPLACE(path, '/iagt/', '/');
UPDATE iagt19_site set path=REPLACE(path, '/iagt/', '/');

UPDATE iagt19_sitemeta set meta_value=REPLACE(meta_value, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
```

### Main site 

```
UPDATE iagt19_posts set post_content=REPLACE(post_content, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
UPDATE iagt19_posts set guid=REPLACE(guid, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
UPDATE iagt19_options set option_value=REPLACE(option_value, 'http://172.104.44.147', 'https://itsagirlthing.live');
UPDATE iagt19_postmeta set meta_value=REPLACE(meta_value, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
```

### Singapore site
```
UPDATE iagt19_2_posts set post_content=REPLACE(post_content, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
UPDATE iagt19_2_posts set guid=REPLACE(guid, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
UPDATE iagt19_2_options set option_value=REPLACE(option_value, 'http://172.104.44.147', 'https://itsagirlthing.live');
UPDATE iagt19_2_postmeta set meta_value=REPLACE(meta_value, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
```

### Philiphines site 
```
UPDATE iagt19_3_posts set post_content=REPLACE(post_content, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
UPDATE iagt19_3_posts set guid=REPLACE(guid, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
UPDATE iagt19_3_options set option_value=REPLACE(option_value, 'http://172.104.44.147', 'https://itsagirlthing.live');
UPDATE iagt19_3_postmeta set meta_value=REPLACE(meta_value, 'http://172.104.44.147/', 'https://itsagirlthing.live/');
```


After doing the above stuffs, the main site will work but the subsites will go to 404 page. 
To fix 404 page of subsites, 

Refer the below link 
- https://wordpress.stackexchange.com/questions/167294/multisite-404-error-for-subdirectory
- `/etc/apache2/sites-enabled/000-default.conf`

In our case the file is below
- `/etc/apache2/sites-available/wordpress.conf`

It needs to look like the attached file
[wordpress.conf](uploads/f7ef3735c2d7e341e2441fb2678680d5/wordpress.conf)










 