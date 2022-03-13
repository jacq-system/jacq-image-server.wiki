Download Link (amd64): <a href="http://131.130.131.9/download/djatoka.dist.tgz+">http://131.130.131.9/download/djatoka.dist.tgz</a><br />
remark: To guarantee smooth operation it is necessary to keep the versions of the individual packeges: JAVA, DJATOKA, TOMCAT included in the downloaded archives.
* Please make sure you extract it and move the content to /opt/djatoka, since unfortunately some paths are still hardcoded in there.
* Configure the shared key and review all other settings in:<br />
<em>/opt/djatoka/apache-tomcat-5.5.33/webapps/jacq-servlet/WEB-INF/ImageServer.properties</em>
* Requirement: ImageMagick (included in the respective Linux distribution)
* Add<br />
<em>cd /opt/djatoka/adore-djatoka-1.1/bin</em><br />
as Line 2 in <em>/opt/djatoka/adore-djatoka-1.1/bin/tomcat.sh</em><br />
(only if using the zip-image, the change is already made in the tgz-image)
* Note: by default djatoka keeps everything inside the /opt/djatoka/data/ folder
* Once this is done please provide the IP / path to the djatoka installation so that we can configure the jacq system accordingly (please also provide the key you configured above)
* Start djatoka using<br />
<em>/opt/djatoka/adore-djatoka-1.1/bin/tomcat.sh start</em>
* Setup a cron job to trigger the image import periodically:<br />
<em>/usr/bin/curl &quot;http://localhost:8080/jacq-servlet/ImageServer?id=1234&amp;method=importImages&amp;key=&lt;your_key&gt;&quot;</em>
* Once you imported your files into the djatoka system they are prepared for web-display by converting them to jpeg2000 and keeping them inside<br />
<em>/opt/djatoka/data/resources/</em><br />
Imported files will be archived in<br />
<em>/opt/djatoka/data/archive/</em><br />
unless you disable archiving in the properties file mentioned above.
* port forwarding to 8080 is obligatory example 1: APACHE as a proxy server example 2: border line server

## Installation instructions based on <a href="/wiki/pages/createpage.action?spaceKey=JACQ2&amp;title=%2Fconfluence%2Fpages%2Fviewpage.action%3FpageId%3D35880974&amp;linkCreation=true&amp;fromPageId=6619320" data-content-title="/confluence/pages/viewpage.action?pageId=35880974"><span style="color: rgb(0,0,238);">UBUNTU</span></a> &amp; <a class="confluence-link createlink" href="/wiki/pages/createpage.action?spaceKey=JACQ2&amp;title=%2Fconfluence%2Fpages%2Fviewpage.action%3FpageId%3D35880977&amp;linkCreation=true&amp;fromPageId=6619320" data-content-title="/confluence/pages/viewpage.action?pageId=35880977"><span style="color: rgb(0,0,238);">FEDORA</span></a> are available.