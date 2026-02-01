=== Cyr to Lat enhanced ===
Contributors: ivijanstefan, creativform, Atrax, SergeyBiryukov, karevn, webvitaly
Tags: cyrillic, transliteration, russian, ukrainian, slugs
Requires at least: 2.3
Tested up to: 6.9
Stable tag: 3.7.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Converts Cyrillic, European and Georgian characters in post, page and term slugs to Latin characters.

== Description ==

Cyr to Lat enhanced converts Cyrillic, European and Georgian characters in post, page and term slugs to Latin characters. It is useful for creating human-readable URLs and consistent slugs across multilingual sites.

This plugin is a fork of the original [cyr2lat](http://wordpress.org/plugins/cyr2lat/) plugin and continues the "cyr3lat" lineage.

= Features =
* Automatically converts existing post, page and term slugs on activation
* Preserves existing post and page permalinks integrity via WordPress old slug handling
* Performs transliteration of attachment file names
* Includes Russian, Belarusian, Ukrainian, Bulgarian and Macedonian characters
* Includes Georgian transliteration table
* Transliteration table can be customized via filter without editing the plugin itself

Based on the original Rus-To-Lat plugin by Anton Skorobogatov.

= Notice =

If you need a more advanced transliteration setup with extended language support, bidirectional conversion, content-level processing and additional controls, you may also want to take a look at the [Transliterator plugin](https://wordpress.org/plugins/serbian-transliteration/).

It is intended for more complex use cases and provides broader functionality beyond slug and filename transliteration.

== Installation ==

1. Upload the `cyr3lat` folder to the `/wp-content/plugins/` directory.
2. Activate the plugin through the "Plugins" menu in WordPress.
3. If your environment has `iconv` enabled, the plugin will use it as a best-effort fallback. If you experience trimmed slugs, unexpected characters, or question marks, please open a support topic and include your server OS, PHP version, and locale.

== Frequently Asked Questions ==

= How can I define my own substitutions? =

Add this code to your theme's `functions.php` file:

`
function my_cyr_to_lat_table( $ctl_table ) {
    $ctl_table['Ъ'] = 'U';
    $ctl_table['ъ'] = 'u';
    return $ctl_table;
}
add_filter( 'ctl_table', 'my_cyr_to_lat_table' );
`

== Changelog ==

= 3.7.1 =
* Adopted plugin maintenance and modernized codebase for current WordPress standards
* Reworked sanitize_title and sanitize_file_name hooks to use proper arguments
* Removed debug_backtrace usage to improve performance and reliability
* Replaced direct database updates with WordPress APIs (wp_update_post, wp_update_term)
* Added background batch processing for existing slugs via WP-Cron
* Improved transliteration handling with locale-aware caching
* General code cleanup and stability improvements

= 3.7 =
* Added prepare() for every SQL query

= 3.6 =
* Added esc_sql for SQL query

= 3.5 =
* Removed quotes from table which added extra dashes

= 3.4 =
* Fixes for Ukrainian characters

= 3.3.3 =
* Bugfix: posts of status "future" were not affected

= 3.3.2 =
* Added support for European diacritics

= 3.3.1 =
* Added Georgian transliteration table
* A problem with some letters causing apostrophes in slugs was resolved

= 3.3 =
* Internal improvements

= 3.2 =
* Added transliteration when publishing via XML-RPC
* Fixed Invalid Taxonomy error when viewing the most used tags

= 3.1 =
* Fixed transliteration when saving a draft

= 3.0 =
* Added automatic conversion of existing post, page and term slugs
* Added saving of existing post and page permalinks integrity
* Added transliteration of attachment file names
* Adjusted transliteration table in accordance with ISO 9 standard
* Included Russian, Belarusian, Ukrainian, Bulgarian and Macedonian characters
* Added filter for the transliteration table

= 2.1 =
* Optimized filter call

= 2.0 =
* Added check for existing terms

= 1.0.1 =
* Updated description

= 1.0 =
* Initial release

== Adoption Notice ==

This plugin represents the continued maintenance of the original "Cyr to Lat enhanced" project originally maintained under the cyr3lat lineage.

The project is being actively maintained to ensure long-term stability, modern compatibility, and responsible maintenance, while preserving the core functionality that made the plugin widely used.

No user data is collected, no tracking is performed, and the plugin remains focused on its original purpose: slug and filename transliteration.

== Credits ==

Original upstream concept: Rus-To-Lat by Anton Skorobogatov
cyr2lat/cyr3lat lineage contributors: karevn, Atrax, SergeyBiryukov, webvitaly

Current maintainer and contributor:
Ivijan Stefan Stipic (INFINITUM FORM)

Additional contributor profiles:
- ivijanstefan
- creativform

== Legal Notice ==

This plugin retains the original GPL license from the upstream versions.

All new contributions are (c) 2025 Ivijan Stefan Stipic and released under the same GPLv2-or-later license.
