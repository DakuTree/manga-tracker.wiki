Want to add support for a new site? Use this guide.

* Create a new site model with the name of site you want to support (Use CamelCase for naming).
  * The site model should use the same format [as the rest](https://github.com/DakuTree/manga-tracker/tree/master/application/models/Tracker/Sites).
* Update the userscript to support the site. Yet again, same format as the rest.
  * Also make sure to update version/date, as well as the .meta.js version/data.
* Create pass/fail tests for the new site in `Sites_Model_test.php`.
* Generate a new site icons spritesheet with the new favicon.
  * Grab the favicon from the site, resize to 16x16 (if not already), rename it to it's domain name (lowercase, replace dots with dashes if needed) & convert to png then place in `public/assets/img/site_icons`.
    * When grabbing the favicon, you could probably use the google favicon tool: https://www.google.com/s2/favicons?domain=DOMAIN
  * Run `generate_spritesheet.php` in the `_scripts` directory. This should update the spritesheet and LESS files.
  * `[NOTE]` This does not generate the new .css files. This has to be done manually (most likely by admin).
* Lastly, make sure to update `README.md`, `application/views/Help.php` & `CHANGELOG.md` with the new site support.
* `[Admin only]` Make sure to update the `tracker_sites` table with the new site so it gets whitelisted.

---
Alternatively, if you are trying to add support for a FoolSlide site and you can run PHP, you can simply generate everything using our custom tool.
* Run `php _scripts/generate_foolslide.php BASEURL CLASSNAME` and everything needed will be updated/generated.
* Example (using an actual site): `php _scripts/generate_foolslide.php https://foolrulez.org/slide/ FoolRulez`