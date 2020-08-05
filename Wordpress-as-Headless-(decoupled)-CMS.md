### Wordpress as Headless CMS:
- https://www.sitepoint.com/wordpress-headless-cms/
- https://www.smashingmagazine.com/2018/10/headless-wordpress-decoupled/ - important

### Setup Wordpress Multisites 
- https://www.wpbeginner.com/glossary/multisite/

### Wordpress REST API Documentations
- https://developer.wordpress.org/rest-api/


### Few REST API Endpoints:

#### ACCESS THE DEFAULT REST API ENDPOINT
- Endpoint : `/wp-json/`
- Example: http://sitename.com/wp-json/    

#### List of post types
- Endpoint: `/wp-json/wp/v2/types/`
- Example: http://sitename.com/wp-json/wp/v2/types/

#### List of posts:
- Endpoint : `/wp/v2/posts/`
- Example: http://sitename.com/wp-json/wp/v2/posts/
- Example of multisite http://sitename.com/vn/wp-json/wp/v2/posts/
`vn` is the vietnam site 


#### List of pages:
- Endpoint : `/wp/v2/pages/`
- Example: http://sitename.com/wp-json/wp/v2/pages/

#### Custom post type in REST API:
By registering the new post type and taxonomy, and setting the `show_in_rest argument to true`, 
WordPress automatically created a REST route in the `/wp/v2/namespace` for custom post type EG: COURSE
- Endpoint : `/wp/v2/CUSTOM_POST_TYPE/`
- Example: http://sitename.com/wp-json/wp/v2/course/

#### Api Endpoint with ID:
- Pages: http://sitename.com/wp-json/wp/v2/pages/8
- Posts: http://sitename.com/wp-json/wp/v2/posts/1
- Custom post type: http://sitename.com/wp-json/wp/v2/CUSTOM_POST_TYPE/2

#### Api Endpoint with slugname:
- Posts: http://sitename.com/wp-json/wp/v2/posts?slug=post-slug
- Pages: http://sitename.com/wp-json/wp/v2/pages?slug=page-slug
- Custom post type: http://sitename.com/wp-json/wp/v2/CUSTOM_POST_TYPE?slug=post-slug

#### To get Featured Image in REST API  
Add `?_embed` at the end of the URL. Take a look at the example below
- https://example.com/wp-json/wp/v2/posts?_embed

Your featured image is in:
- `[your-data]._embedded['wp:featuredmedia']['0'].source_url`


Notice that the `wp/v2/` marks the reserved `core endpoints` like posts, pages, media, taxonomies, categories, and so on.


## Plugins to consider 

- Advanced Custom Fields
- ACF to REST API
- WP-REST-API V2 Menus
- JWT Authentication for WP REST API
- Polylang
- WPGraphQL WordPress Plugin (https://docs.wpgraphql.com/getting-started/install-and-activate)
- Decoupled JSON Content plugin (make the response faster) https://github.com/infinum/decoupled-json-content
- WP Extended Search


### Custom plugin for Multisite REST API : (https://git.tusisobar.com/branded/iagt/issues/7)
- Endpoint: `wp/v2/sites/`
- Example:  http://sitename.com/wp-json/wp/v2/sites/   

### Custom plugin for Polylang REST API: (https://git.tusisobar.com/branded/iagt/issues/8)
###### Reference Link
- https://nology.de/wordpress-api-v2-with-polylang-and-acf.html
- https://wordpress.org/support/topic/any-way-to-get-translated-post-through-wp-rest-api/

##### List all the languages in site: 
- Endpoint: `polylang/v2/languages`
- Example: http://sitename.com/sg/wp-json/polylang/v2/languages

##### Content Based on Languages: 
- Enpoint: `/wp/v2/pages?lang=en`  or `/wp/v2/pages?lang=zh`
- Example 1: http://sitename.com/sg/wp-json/wp/v2/pages?lang=en - english content
- Example 2: http://sitename.com/sg/wp-json/wp/v2/pages?lang=zh - chinese content

##### Custom plugin to make the same slug for all the languages in Polylang: (https://git.tusisobar.com/branded/iagt/issues/9)
https://github.com/grappler/polylang-slug


### Menu API ENDPOINT: WP-REST-API V2 Menus Plugin
- Endpoint: 
    GET `/menus/v1/menus`
   
    GET `/menus/v1/menus/{slug}`

    GET `/menus/v1/locations`
    
    GET `/menus/v1/locations/{slug}`

- http://sitename.com/iagt/sg/wp-json/menus/v1/menus/main-menu-english

Using the above plugin for menu, normally the menu json array won't  give the slugname. So in the application, we can get the slugname from `url`.  eg: `$slug = basename('http://localhost/iagt/sg/en/about-us/');`


### Custom plugin for WP REST API V2 OPTIONS (wp_options) (https://git.tusisobar.com/branded/iagt/issues/10)
- Endpoint
    GET `/wp/v2/options/`  -  specified whitelisted options

    GET `/wp/v2/options/siteurl` - Select only one option eg: siteurl

    GET `/wp/v2/alloptions/` -  All the wordpress options are shown

    GET `/wp/v2/logo/` -  site logo

    GET `/wp/v2/favicon/` - site icon (favicon)

### Contact Form 7

- Endpoint
 - POST `http://www.yourdomain.com/wp-json/contact-form-7/v1/contact-forms/26/feedback`
 - POST `http://www.yourdomain.com/vn/wp-json/contact-form-7/v1/contact-forms/26/feedback`

http://www.yourdomain.com → with your domain name
http://www.yourdomain.com/vn/ - with domain name for multisite
26 → This is contact form 7 id. for eg: [contact-form-7 id=”26" title=”Contact me”]. 
You will see this, once you install contact form 7 in your wordpress backend.


For Site  Global Search, its a default feature in WordPress, 

### Site Global Search Results:

* `/wp/v2/search`
* eg: https://example.com/wp-json/wp/v2/search

```
Search post example, “/wp-json/wp/v2/posts?search=testing post”
Search page example, “/wp-json/wp/v2/pages?search=home”
Search custom post type example, “/wp-json/wp/v2/product?search=ipod”
```
- Install plugin `WP Extended Search` To Control WordPress default search to search in Post Meta, Categories, Tags or Custom Taxonomies via admin settings.


### WOOCOMMERCE REST API:
- https://woocommerce.github.io/woocommerce-rest-api-docs


## Reference Link for REST API:
- https://www.cloudways.com/blog/install-wordpress-rest-api-to-fetch-posts/#get-a-post
- https://clarencepearson.com/advanced-custom-fields-rest-api/
- https://firxworx.com/blog/wordpress/using-the-wordpress-rest-api-with-jwt-authentication/



Note: all the mentioned custom plugins are created and its available in wp-content/plugin folder.






