##### tracker.codeanimu.net.conf
```apache
<VirtualHost *:80>
	ServerName tracker.codeanimu.net
	ServerAlias dev.tracker.codeanimu.net
	ServerAlias test.tracker.codeanimu.net

	ServerAdmin admin@codeanimu.net

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn, error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/tracker.codeanimu.net/error.log
	CustomLog ${APACHE_LOG_DIR}/tracker.codeanimu.net/access.log combined

	# OPTIONS
	Options -MultiViews

	#Always HTTPS, no WWW.
	<If "%{HTTP_HOST} == 'dev.tracker.codeanimu.net'">
		Redirect permanent / https://dev.tracker.codeanimu.net/
	</If>
	<ElseIf "%{HTTP_HOST} == 'test.tracker.codeanimu.net'">
		Redirect permanent / https://test.tracker.codeanimu.net/
	</ElseIf>
	<Else>
		Redirect permanent / https://tracker.codeanimu.net/
	</Else>
</VirtualHost>
```

##### tracker.codeanimu.net-le-ssl.conf
```apache
<IfModule mod_ssl.c>
	<VirtualHost *:443>
		ServerName tracker.codeanimu.net
		ServerAlias dev.tracker.codeanimu.net
		ServerAlias test.tracker.codeanimu.net

		ServerAdmin admin@codeanimu.net

		VirtualDocumentRoot /var/www/tracker.codeanimu.net/%1/public_html/public

		# Available loglevels: trace8, ..., trace1, debug, info, notice, warn, error, crit, alert, emerg.
		# It is also possible to configure the loglevel for particular modules, e.g.
		#LogLevel info ssl:warn

		ErrorLog ${APACHE_LOG_DIR}/tracker.codeanimu.net/error.log
		CustomLog ${APACHE_LOG_DIR}/tracker.codeanimu.net/access.log combined

		#https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security
		Header always set Strict-Transport-Security "max-age=16070400; includeSubDomains"

		#SSL
		SSLCertificateFile /etc/letsencrypt/live/tracker.codeanimu.net/fullchain.pem
		SSLCertificateKeyFile /etc/letsencrypt/live/tracker.codeanimu.net/privkey.pem
		Include /etc/letsencrypt/options-ssl-apache.conf

		# OPTIONS
		Options -MultiViews

		## Caching ##
		<FilesMatch "\.min\.(js|css)$">
			ExpiresActive On
			ExpiresDefault "access plus 1 week"
		</FilesMatch>

		SetEnvIf Host tracker.codeanimu.net$      CI_ENV=production
		SetEnvIf Host dev.tracker.codeanimu.net$  CI_ENV=development
		SetEnvIf Host test.tracker.codeanimu.net$ CI_ENV=testing
	</VirtualHost>
</IfModule>
```

##### static.tracker.codeanimu.net.conf
```apache
<IfModule mod_ssl.c>
	<VirtualHost *:443>
		ServerName tracker.codeanimu.net
		ServerAlias dev.tracker.codeanimu.net
		ServerAlias test.tracker.codeanimu.net

		ServerAdmin admin@codeanimu.net

		VirtualDocumentRoot /var/www/tracker.codeanimu.net/%1/public_html/public

		# Available loglevels: trace8, ..., trace1, debug, info, notice, warn, error, crit, alert, emerg.
		# It is also possible to configure the loglevel for particular modules, e.g.
		#LogLevel info ssl:warn

		ErrorLog ${APACHE_LOG_DIR}/tracker.codeanimu.net/error.log
		CustomLog ${APACHE_LOG_DIR}/tracker.codeanimu.net/access.log combined

		#https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security
		Header always set Strict-Transport-Security "max-age=16070400; includeSubDomains"

		#SSL
		SSLCertificateFile /etc/letsencrypt/live/tracker.codeanimu.net/fullchain.pem
		SSLCertificateKeyFile /etc/letsencrypt/live/tracker.codeanimu.net/privkey.pem
		Include /etc/letsencrypt/options-ssl-apache.conf

		# OPTIONS
		Options -MultiViews

		## Caching ##
		<FilesMatch "\.min\.(js|css)$">
			ExpiresActive On
			ExpiresDefault "access plus 1 week"
		</FilesMatch>

		<If "%{HTTP_HOST} == 'dev.tracker.codeanimu.net'">
			Require expr %{REMOTE_ADDR} == 'MY_IP'
		</If>

		<If "%{HTTP_HOST} == 'test.tracker.codeanimu.net'">
			Require expr %{REMOTE_ADDR} == 'MY_IP'
		</If>

		SetEnvIf Host tracker.codeanimu.net$      CI_ENV=production
		SetEnvIf Host dev.tracker.codeanimu.net$  CI_ENV=development
		SetEnvIf Host test.tracker.codeanimu.net$ CI_ENV=testing

		<Directory />
			RewriteEngine On

			#TODO: Remove this on production.
			RewriteCond %{HTTP_HOST} ^tracker.codeanimu.net$ [NC]
			RewriteRule ^favicon\.ico$ favicon.production.ico [NC,QSA]
			RewriteCond %{HTTP_HOST} ^test.tracker.codeanimu.net$ [NC]
			RewriteRule ^favicon\.ico$  favicon.testing.ico [NC,QSA]
			RewriteCond %{HTTP_HOST} ^dev.tracker.codeanimu.net$ [NC]
			RewriteRule ^favicon\.ico$ favicon.development.ico [NC,QSA]

			RewriteCond %{REQUEST_FILENAME} !-f
			RewriteCond %{REQUEST_FILENAME} !-d
			RewriteRule ^(.*)$ index.php/$1 [L]
		</Directory>
		
		#TEMP
		<LocationMatch "/ajax/userscript/update$">
			Header add Access-Control-Allow-Origin "*"
		</LocationMatch>
	</VirtualHost>
</IfModule>
```

##### static.tracker.codeanimu.net-le-ssl.conf
```apache
<IfModule mod_ssl.c>
	<VirtualHost *:443>
		ServerName static.tracker.codeanimu.net
		ServerAlias static.dev.tracker.codeanimu.net
		ServerAlias static.test.tracker.codeanimu.net

		ServerAdmin admin@codeanimu.net

		VirtualDocumentRoot /var/www/tracker.codeanimu.net/%2/public_html/public/assets
	
		# Available loglevels: trace8, ..., trace1, debug, info, notice, warn, error, crit, alert, emerg.
		# It is also possible to configure the loglevel for particular modules, e.g.
		#LogLevel info ssl:warn

		ErrorLog ${APACHE_LOG_DIR}/tracker.codeanimu.net/error.log
		CustomLog ${APACHE_LOG_DIR}/tracker.codeanimu.net/access.log combined

		#https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security
		Header always set Strict-Transport-Security "max-age=16070400; includeSubDomains"

		#SSL
		SSLCertificateFile /etc/letsencrypt/live/tracker.codeanimu.net/fullchain.pem
		SSLCertificateKeyFile /etc/letsencrypt/live/tracker.codeanimu.net/privkey.pem
		Include /etc/letsencrypt/options-ssl-apache.conf

		### OPTIONS ###
		Options -MultiViews -Indexes
		#CHECK: Does this even work without specifying directory?

		## Caching ##
		<FilesMatch "\.min\.(js|css)$">
			ExpiresActive On
			ExpiresDefault "access plus 1 week"
		</FilesMatch>
	</VirtualHost>
</IfModule>
```