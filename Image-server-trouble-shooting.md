On this page the most common issues during operation of the Djatoka Image Server - Adore Viewer are listed (will be updated as necessary)
## issue: images not correctly displayed in viewer &quot;flying rectangles&quot;:
* error logs and origin (apache, system, etc.): <em>/logs/...</em>
* error message: <em>####</em>
* steps taken to resolve issues: <em>stop image server</em>, <em>remount file shares</em>, <em>restart image server</em>

## issue: error message in the viewer &quot;No response from server ../adore-djatoka/resolver&quot;:
* example provoking this error message: <a href="http://131.130.131.10/djatoka/jacq-viewer/viewer.html?rft_id=wu_0991"><span style="color: rgb(0,0,238);">{+}</span></a><a href="http://131.130.131.10/djatoka/jacq-viewer/viewer.html?rft_id=wu_0991+">http://131.130.131.10/djatoka/jacq-viewer/viewer.html?rft_id=wu_0991+</a><br />reason for this message is that there is no image in the system nor in the SQLite Database
* solution:
* correct the Herbarium Number / Barcode in the specimen record or
* correct the file name of the image and import or
* remove the image link on the specimen record or
* image was not imported

## issue: &quot;Image location not set in IIP constructor options&quot; – <strong><span style="color: rgb(255,0,0);">work in progress</span></strong>
* background: image.php is called from scripts - INPUT: listSpecimens.php or editSpecimens.php | OUTPUT: results.php or detail.php - and sends a request to the image server on the basis of the &quot;specimens_ID&quot; and &quot;digital_image&quot; pair<br />the answer of the image server shall be a list of found images from 1-n in the case to list is empty example : <a href="http://herbarium-prc.natur.cuni.cz/jacq-viewer/viewer.html?rft_id=&amp;identifiers=+">http://herbarium-prc.natur.cuni.cz/jacq-viewer/viewer.html?rft_id=&amp;identifiers=</a><br />an error message is displayed &quot;Image location not set in IIP constructor options&quot;<br />&quot;workaround&quot;: image.php can deal with &quot;empty lists&quot;<br />tobedone: redesign of the script &quot;image.php&quot;
