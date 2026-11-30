=== Laposta Signup Embed ===
Contributors: roelbousardt, stijnvanderree
Tags: laposta, nieuwsbrieven, aanmelden, formulier, AVG, newsletters, subscribe, form
Requires at least: 5.0
Tested up to: 7.2
Requires PHP: 7.1
Stable tag: 1.6.4
License: BSD 2-Clause License

Laposta is a Dutch email marketing solution.
This plugin can be used to load any of your Laposta embedded registration forms.


== Installation ==

Unzip the file in the plugins directory, and activate the plugin in the
Plugins screen. Then go to the Settings to setup the connection to Laposta and rendering of the form.

== Screenshots ==

1. Settings: Show on every page

2. Settings: Show on specific pages by using a shortcode


== Frequently Asked Questions ==

= My lists or forms are not being shown. What should I do?  =

Please login to your admin dashboard and go to "Settings" -> "Laposta Signup Embed" and click on the button with the text "Reset Cache"
If this doesn't fix the issue, please check the settings of the embedded form in the laposta.nl environment.

= Mijn lijsten of formulieren worden niet getoond. Wat kan ik doen?  =

Login op uw admin dashboard en ga naar "Instellingen" -> "Laposta Signup Embed" en klik op de knop met de tekst "Reset Cache"
Als dit het probleem niet oplost, controleer dan de instellingen van het ingebed aanmeldformulier op laposta.nl.


== Upgrade Notice ==

= 1.6.4 =
Tested with WordPress 7.2.

== Changelog ==

= 1.6.4 =
- Tested with WordPress 7.2.

= 1.6.3 =
- Tested up to WordPress 7.1

= 1.6.2 =
- Tested up to WordPress 7.0

= 1.6.1 =
* Fixed: Corrected the Laposta API v2 PHP threshold to PHP 8.1 and newer. PHP 8.0 now correctly continues to use the legacy v1.6 wrapper.

= 1.6.0 =
* Added: Composer package metadata for Composer-managed installs.
* Changed: Switched the bundled Laposta API v2 runtime to the version-scoped `LapostaApi230` namespace.

= 1.5.2 =
* Changed: Updated the plugin homepage URL.

= 1.5.1 =
* Fixed: Switched to the scoped Laposta API PHP wrapper v2 autoload setup to avoid dependency namespace collisions.

= 1.5.0 =
* Added: Bundled Laposta API PHP wrapper v2.0.1 for compatibility with PHP >= 8.0.
* Maintained: Laposta API wrapper v1.6 remains included for PHP < 8.0 compatibility.


= 1.4.1 =
* Fixed an issue where the shortcode was not executing correctly in WordPress 6.7.


= 1.4.0 =
* Important Notice: The plugin settings have been relocated. You can now access them directly from the main menu instead of the settings submenu.


= 1.3.0 =
* Tested up to 6.6


= 1.2.0 =
* Tested up to 6.5


= 1.1.1 =
* Added CSRF protection for clean cache implementation & tested up to 6.3


= 1.1.0 =
* Tested up to 6.1


= 1.0.0 =
* Plugin initialised
