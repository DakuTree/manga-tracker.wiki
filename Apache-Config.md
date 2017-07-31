##### traackr.conf
```apache
<VirtualHost *:80>
	ServerName trackr.moe
	ServerAlias dev.trackr.moe #We probably shouldn't enable this...
	ServerAlias www.trackr.moe

	ServerAdmin admin@trackr.moe

	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/trackr.moe/error.log
	CustomLog ${APACHE_LOG_DIR}/trackr.moe/access.log combined

	# OPTIONS
	Options -MultiViews -Indexes

	#Redirect non-www to www & http to https
	<If "%{HTTP_HOST} == 'dev.trackr.moe'">
		Redirect permanent / https://dev.trackr.moe/
	</If>
	<Else>
		Redirect permanent / https://trackr.moe/
	</Else>
</VirtualHost>
```

##### trackr.moe-le-ssl.conf
```apache
<IfModule mod_ssl.c>
	<VirtualHost *:443>
		ServerName trackr.moe
		ServerAlias dev.trackr.moe #We probably shouldn't enable this...
		ServerAlias www.trackr.moe

		ServerAdmin admin@trackr.moe

		VirtualDocumentRoot /var/www/trackr.moe/%1/public_html/public
		#LogLevel info ssl:warn

		ErrorLog ${APACHE_LOG_DIR}/trackr.moe/error.log
		CustomLog ${APACHE_LOG_DIR}/trackr.moe/access.log combined

		#https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security
		Header always set Strict-Transport-Security "max-age=16070400; includeSubDomains"

		#SSL
		SSLCertificateFile /etc/letsencrypt/live/static.trackr.moe/fullchain.pem
		SSLCertificateKeyFile /etc/letsencrypt/live/static.trackr.moe/privkey.pem
		Include /etc/letsencrypt/options-ssl-apache.conf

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
		SetEnvIf Host trackr.moe$      CI_ENV=production
		SetEnvIf Host dev.trackr.moe$  CI_ENV=development

		# Rewrite favicon & index.php
		# LogLevel alert rewrite:trace6
		<Directory />
			RewriteEngine On

			#TODO: Remove this on production.
			RewriteCond %{HTTP_HOST} ^trackr.moe [NC]
			RewriteRule favicon\.ico$ favicon.production.ico [NC,QSA]
			RewriteCond %{HTTP_HOST} ^dev.trackr.moe$ [NC]
			RewriteRule favicon\.ico$ favicon.development.ico [NC,QSA]

			RewriteCond %{REQUEST_FILENAME} !-f
			RewriteCond %{REQUEST_FILENAME} !-d
			RewriteCond %{REQUEST_URI} !^/favicon\.ico$
			RewriteRule ^(.*)$ index.php/$1 [L]
		</Directory>

		#TEMP | Allow CORS for userscript
		<LocationMatch "/ajax/userscript/(update|report_bug|favourite)$">
			Header add Access-Control-Allow-Origin "*"
		</LocationMatch>

		#Filename-based cache busting
		<DirectoryMatch /userscripts/assets/>
			RewriteEngine On
			RewriteCond %{REQUEST_FILENAME} !-f
			RewriteRule ^(.+)\.(\d+)\.(bmp|css|cur|gif|ico|jpe?g|js|png|svgz?|webp|webmanifest)$ $1.$3 [L]
		</DirectoryMatch>
	</VirtualHost>
</IfModule>
```

##### static.trackr.moe.conf
```apache
<VirtualHost *:80>
	ServerName static.trackr.moe
	ServerAlias static.dev.trackr.moe

	ServerAdmin admin@trackr.moe

	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/trackr.moe/error.log
	CustomLog ${APACHE_LOG_DIR}/trackr.moe/access.log combined

	# OPTIONS
	Options -MultiViews -Indexes

	#Redirect http to https
	<If "%{HTTP_HOST} == 'static.dev.trackr.moe'">
		Redirect permanent / https://static.dev.trackr.moe/
	</If>
	<Else>
		Redirect permanent / http://static.trackr.moe
	</Else>
</VirtualHost>
```

##### static.trackr.moe-le-ssl.conf
```apache
<IfModule mod_ssl.c>
	<VirtualHost *:443>
		ServerName static.trackr.moe
		ServerAlias static.dev.trackr.moe #We probably shouldn't enable this..

		ServerAdmin admin@trackr.moe

		VirtualDocumentRoot /var/www/trackr.moe/%2/public_html/public/assets
		#LogLevel info ssl:warn

		ErrorLog ${APACHE_LOG_DIR}/trackr.moe/error.log
		CustomLog ${APACHE_LOG_DIR}/trackr.moe/access.log combined

		#https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security
		Header always set Strict-Transport-Security "max-age=16070400; includeSubDomains"

		#SSL
		SSLCertificateFile /etc/letsencrypt/live/static.trackr.moe/fullchain.pem
		SSLCertificateKeyFile /etc/letsencrypt/live/static.trackr.moe/privkey.pem
		Include /etc/letsencrypt/options-ssl-apache.conf

		#Restrict dev to local
		<If "%{HTTP_HOST} == 'dev.static.trackr.moe'">
			Require expr %{REMOTE_ADDR} == '-'
		</If>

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