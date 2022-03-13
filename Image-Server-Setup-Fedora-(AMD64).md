## Setup
`yum install ImageMagick libnsl`<br>
`yum upgrade`<br>
`wget http://131.130.131.9/download/djatoka.dist.tgz`<br>
`cd /opt`<br>
`tar -xf /root/djatoka.dist.tgz`<br>
`mv djatoka.dist djatoka`<br>
`adduser djatoka`<br>
`chown -R djatoka:djatoka djatoka`

## Testing functionality
* check basic functionality of djatoka using image magick components:<br>
`cd /opt/djatoka/adore-djatoka-1.1/bin`<br>
`./compress.sh -i ../etc/test.jpg -o ../etc/test.jp2`<br>
`./extract.sh -i ../etc/test.jp2 -o ../etc/test-size1.jpg -l 1`<br>
Verify that ../etc/test-size1.jpg exists and can be opened using an image viewer.
* start djatoka server<br>
`/opt/djatoka/adore-djatoka-1.1/bin/tomcat.sh start`
* check importing rountine:<br>
copy a tif-Image to data/import<br>
`/usr/bin/curl "http://localhost:8080/jacq-servlet/ImageServer?id=1234&method=importImages&key=<your_key>" `<br>
check if tif-image is now in archive and jp2-image is in resources

## APACHE redirect
`yum install httpd`
* now make a file (eg. djatoka.conf) in /etc/httpd/conf.d with<br>
`<VirtualHost *:80>`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`ProxyRequests On`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`ProxyPass /djatoka/ http://localhost:8080/`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`ProxyPassReverse /djatoka/ http://localhost:8080/`<br>
`</VirtualHost>`
* finalize by restarting APACHE<br>
`systemctl restart httpd`