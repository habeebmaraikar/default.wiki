We installed wordpress on lamp and cannot update themes or install plugins.
I get an "unable to create directory" error when I try to. When I spoke with support they told me to do this:

Login to server and type the below command

`chown -R www-data /var/www/wordpress`

`www-data` is `group` for wordpress , in our case `user` is `root`


This will help to upload images, update plugins and themes