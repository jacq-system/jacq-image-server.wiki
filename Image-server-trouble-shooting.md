
<p>On this page the most common issues during operation of the Djatoka Image Server - Adore Viewer are listed (will be updated as necessary) </p>
<ul>
<li>
<p>issue: images not correctly displayed in viewer &quot;flying rectangles&quot;:</p></li></ul>
<p style="margin-left: 60.0px;">error logs and origin (apache, system, etc.): <em>/logs/...</em> </p>
<p style="margin-left: 60.0px;">error message: <em>####</em> </p>
<p style="margin-left: 60.0px;">steps taken to resolve issues: <em>stop image server</em>, <em>remount file shares</em>, <em>restart image server</em> </p>
<ul>
<li>
<p>issue: error message in the viewer &quot;No response from server ../adore-djatoka/resolver&quot;:</p></li></ul>
<p style="margin-left: 60.0px;">example provoking this error message: <a href="http://131.130.131.10/djatoka/jacq-viewer/viewer.html?rft_id=wu_0991"><span style="color: rgb(0,0,238);">{+}</span></a><a href="http://131.130.131.10/djatoka/jacq-viewer/viewer.html?rft_id=wu_0991+">http://131.130.131.10/djatoka/jacq-viewer/viewer.html?rft_id=wu_0991+</a><br />reason for this message is that there is no image in the system nor in the SQLite Database </p>
<p style="margin-left: 90.0px;">solution:<br />correct the Herbarium Number / Barcode in the specimen record or </p>
<p style="margin-left: 90.0px;">correct the file name of the image and import or </p>
<p style="margin-left: 90.0px;">remove the image link on the specimen record or </p>
<p style="margin-left: 90.0px;">image was not imported</p>
<ul>
<li>
<p>issue: &quot;Image location not set in IIP constructor options&quot; &ndash; <strong><span style="color: rgb(255,0,0);">work in progress</span></strong></p></li></ul>
<p style="margin-left: 60.0px;">background: image.php is called from scripts - INPUT: listSpecimens.php or editSpecimens.php | OUTPUT: results.php or detail.php - and sends a request to the image server on the basis of the &quot;specimens_ID&quot; and &quot;digital_image&quot; pair<br />the answer of the image server shall be a list of found images from 1-n in the case to list is empty example : <a href="http://herbarium-prc.natur.cuni.cz/jacq-viewer/viewer.html?rft_id=&amp;identifiers=+">http://herbarium-prc.natur.cuni.cz/jacq-viewer/viewer.html?rft_id=&amp;identifiers=</a><br />an error message is displayed &quot;Image location not set in IIP constructor options&quot;<br />&quot;workaround&quot;: image.php can deal with &quot;empty lists&quot;<br />tobedone: redesign of the script &quot;image.php&quot; </p>