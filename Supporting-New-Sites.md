Want to add support for a new site? Use this guide.

* Create a new site model with the name of site you want to support (Use CamelCase for naming).
  * The site model should use the same format [as the rest](https://github.com/DakuTree/manga-tracker/tree/master/application/models/Tracker/Sites).
* Update the userscript to support the site. Yet again, same format as the rest.
  * Also make sure to update version/date, as well as the .meta.js version/data.
* Create pass/fail tests for the new site in `Sites_Model_test.php`.
* Generate a new site icons spritesheet with the new favicon.
  * Grab the favicon from the site, resize to 16x16 (if not already), rename it to it's domain name (lowercase, replace dots with dashes if needed) & convert to png then place in `public/assets/img/site_icons`.
  * Go to https://draeton.github.io/stitches/, make sure settings are horizontal/less/sprite/2px then __save__. After which, clear the existing icons then drag the existing site icons over (the files, _not_ the folder).
  * Go to downloads, click Spritesheet. This should download a file called `spritesheet.png`, rename this to `sites.png` and overwrite the file in `public\assets\img`.
  * Under downloads click LESS. Copy  everything under `display: block` in `.sprite` and overwrite the existing `&.sprite-` classes in `public\assets\less\modules\icons.less`. Also make sure to bump up @cache-version by one.
  * `[NOTE]` This does not generate the new .css files. This has to be done manually (most likely by admin).
* Lastly, make sure to update `README.md`, `application/views/Help.php` & `CHANGELOG.md` with the new site support.
* `[Admin only]` Make sure to update the `tracker_sites` table with the new site so it gets whitelisted.