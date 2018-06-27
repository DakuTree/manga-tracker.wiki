##### traackr.conf
```apache
<VirtualHost *:80>
	ServerName trackr.moe
	ServerAlias www.trackr.moe

	ServerAdmin admin@trackr.moe

	DocumentRoot /var/www/trackr.moe/current/public
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/trackr.moe/error.log
	CustomLog ${APACHE_LOG_DIR}/trackr.moe/access.log combined

	# OPTIONS
	Options -MultiViews -Indexes

	#Redirect non-www to www & http to https
	Redirect permanent / https://trackr.moe/
</VirtualHost>
```

##### trackr.moe-le-ssl.conf
```apache
<IfModule mod_ssl.c>
	<VirtualHost *:443>
		ServerName trackr.moe
		ServerAlias www.trackr.moe

		ServerAdmin admin@trackr.moe

		DocumentRoot /var/www/trackr.moe/current/public
		#LogLevel info ssl:warn

		ErrorLog ${APACHE_LOG_DIR}/trackr.moe/error.log
		CustomLog ${APACHE_LOG_DIR}/trackr.moe/access.log combined

		#https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security
		Header always set Strict-Transport-Security "max-age=16070400; includeSubDomains"

		#SSL
		Include /etc/letsencrypt/options-ssl-apache.conf
		SSLCertificateFile /etc/letsencrypt/live/trackr.moe/fullchain.pem
		SSLCertificateKeyFile /etc/letsencrypt/live/trackr.moe/privkey.pem

		#Redirect www to non-www
		<If "%{HTTP_HOST} == 'www.trackr.moe'">
			Redirect permanent / https://trackr.moe/
		</If>

		# OPTIONS
		Options -MultiViews -Indexes

		# CACHING
		<FilesMatch "\.min\.(js|css)$">
			ExpiresActive On
			ExpiresDefault "access plus 1 week"
		</FilesMatch>

		### SETUP ENVIROMENT ###
		SetEnv CI_ENV production

		# Rewrite favicon & index.php
		# LogLevel alert rewrite:trace6
		<Directory />
			RewriteEngine On

			RewriteCond %{REQUEST_FILENAME} !-f
			RewriteCond %{REQUEST_FILENAME} !-d
			RewriteCond %{REQUEST_URI} !^/favicon\.ico$
			RewriteRule ^(.*)$ index.php/$1 [L]
		</Directory>

		#TEMP | Allow CORS for userscript
		<LocationMatch "/ajax/userscript/(update|favourite)$">
			Header add Access-Control-Allow-Origin "*"
		</LocationMatch>

		#Filename-based cache busting
		# <DirectoryMatch "^/userscripts/(assets|sites)/">
			# RewriteEngine On
			# RewriteCond %{REQUEST_FILENAME} !-f
			# RewriteRule ^(.+)\.(\d+)\.(bmp|css|cur|gif|ico|jpe?g|js|png|svgz?|webp|webmanifest)$ $1.$3 [L]
		# </DirectoryMatch>
		
		#Filename-based cache busting
		<DirectoryMatch /userscripts/assets/>
			RewriteEngine On
			RewriteCond %{REQUEST_FILENAME} !-f
			RewriteRule ^(.+)\.(\d+)\.(bmp|css|cur|gif|ico|jpe?g|js|png|svgz?|webp|webmanifest)$ $1.$3 [L]
		</DirectoryMatch>

		#Filename-based cache busting
		<DirectoryMatch /userscripts/sites/>
			RewriteEngine On
			RewriteCond %{REQUEST_FILENAME} !-f
			RewriteRule ^(.+)\.(\d+)\.(bmp|css|cur|gif|ico|jpe?g|js|png|svgz?|webp|webmanifest)$ $1.$3 [L]
		</DirectoryMatch>

		# Whoops, apparently this was front-facting at some point. This is a temp solution to remove from google.
		<Location /debug>
			RewriteCond %{REMOTE_ADDR} !^111.222.333.444$
			RewriteRule ^ - [R=404,L]
		</Location>
</VirtualHost>
</IfModule>
```

##### static.trackr.moe.conf
```apache
<VirtualHost *:80>
	ServerName static.trackr.moe

	DocumentRoot /var/www/trackr.moe/current/public/assets

	ServerAdmin admin@trackr.moe

	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/trackr.moe/error.log
	CustomLog ${APACHE_LOG_DIR}/trackr.moe/access.log combined

	# OPTIONS
	Options -MultiViews -Indexes

	#Redirect http to https
	Redirect permanent / https://static.trackr.moe/
</VirtualHost>

```

##### static.trackr.moe-le-ssl.conf
```apache
<IfModule mod_ssl.c>
	<VirtualHost *:443>
		ServerName static.trackr.moe

		ServerAdmin admin@trackr.moe

		DocumentRoot /var/www/trackr.moe/current/public/assets
		#LogLevel info ssl:warn

		ErrorLog ${APACHE_LOG_DIR}/trackr.moe/error.log
		CustomLog ${APACHE_LOG_DIR}/trackr.moe/access.log combined

		#https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security
		Header always set Strict-Transport-Security "max-age=16070400; includeSubDomains"

		#SSL
		Include /etc/letsencrypt/options-ssl-apache.conf
		SSLCertificateFile /etc/letsencrypt/live/trackr.moe/fullchain.pem
		SSLCertificateKeyFile /etc/letsencrypt/live/trackr.moe/privkey.pem

		# OPTIONS
		Options -MultiViews -Indexes
		
		# CACHING
		<FilesMatch "\.min\.(js|css)$">
			ExpiresActive On
			ExpiresDefault "access plus 1 week"
		</FilesMatch>

		<IfModule mod_headers.c>
			Header unset ETag
		</IfModule>

		#Filename-based cache busting
		<Directory />
			RewriteEngine On
			RewriteCond %{REQUEST_FILENAME} !-f
			RewriteRule ^(.+)\.(\d+)\.(bmp|css|cur|gif|ico|jpe?g|js|png|svgz?|webp|webmanifest)$ $1.$3 [L]
		</Directory>
</VirtualHost>
</IfModule>

```