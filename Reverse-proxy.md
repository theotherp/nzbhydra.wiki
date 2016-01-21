Set the base URL in the main settings to the full URL like "https://mydomain.com/nzbhydra".

# Apache
	<VirtualHost *:1234>
		SSLProxyEngine On
		SSLProxyCheckPeerCN off
		SSLProxyCheckPeerExpire off
		SSLEngine on
		SSLCertificateFile /etc/apache2/ssl/nzbhydra.crt
		SSLCertificateKeyFile /etc/apache2/ssl/nzbhydra.key
		SSLProtocol all -SSLv2 -SSLv3
		SSLHonorCipherOrder On
		SSLCipherSuite "EECDH+ECDSA+AESGCM EECDH+aRSA+AESGCM EECDH+ECDSA+SHA384 EECDH+ECDSA+SHA256 EECDH+aRSA+SHA384 EECDH+aRSA+SHA256 EECDH+aRSA+RC4 EECDH EDH+aRSA RC4 !aNULL !eNULL !LOW !3DES !MD5 !EXP !PSK !SRP !DSS"

		ProxyPass /nzbhydra/ http://localhost:5075/nzbhydra/
		ProxyPassReverse /nzbhydra/ http://localhost:5075/nzbhydra/
	</VirtualHost>
The last two lines of the VirtualHost entry are the important ones.

# nginx
	server {
		listen       443 ssl;
		server_name  localhost;

		ssl_certificate      nzbhydra.crt;
		ssl_certificate_key  nzbhydra.key;

		ssl_session_cache    shared:SSL:1m;
		ssl_session_timeout  5m;

		ssl_ciphers  HIGH:!aNULL:!MD5;
		ssl_prefer_server_ciphers  on;

		location /nzbhydra/ {
			proxy_set_header X-Forwarded-Host $host;
			proxy_set_header X-Forwarded-Server $host;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_pass http://localhost:5075/nzbhydra/;
		}
	}