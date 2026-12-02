=== Campaign Link Inspector ===
Contributors: lwitsolutions
Tags: analytics, campaign, utm, links, marketing
Requires at least: 6.2
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 0.3.1
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Inspect campaign links in stored WordPress posts and pages. No tracking, account, external requests or automatic link changes.

== Description ==

Campaign Link Inspector finds questionable campaign parameters in saved anchor links.
Open Tools > Campaign Links and inspect content in batches, with an edit link for each finding.

Checks include repeated or empty UTM parameters, parameter capitalization,
source/medium capitalization, whitespace, malformed percent encoding, missing
recommended campaign fields, same-host campaign links, fragment parameters and
possible sensitive query parameters. Findings are review prompts, not proof of
incorrect attribution, delivery to Google Analytics or legal compliance.

The plugin does not render shortcodes, dynamic blocks, menus, reusable block references
or page-builder metadata. It reads stored HTML anchor tags in posts and pages.
Drafts, scheduled and private content are included only for an administrator
who can edit the content item. User-triggered scans process ten items per batch.
Each item is limited to 2 MB, 5,000 anchors and 100 finding rows for resource safety.
An incomplete item is explicitly reported. A CSV contains only the current batch.
The list is read live; concurrent content changes can affect pagination.
Other plugins can filter the queried content list.

= Privacy =

No external requests, telemetry, cookies, visitor tracking or remote libraries
are introduced by this plugin. No report, setting, content copy or scheduled task
is stored. Reports are returned to the requesting administrator's browser.
CSV export is created locally in that browser. Report URLs omit query values,
credentials and fragments, but content titles and URL paths may still be sensitive.
Existing WordPress access/server logs and other plugins are outside this plugin's control.

= Interpretation =

Same-host UTM links need review, not automatic removal. GA4 does not create a new
session just because a campaign changes. Source, medium and campaign are a
recommended consistent set, not a claim that every possible campaign needs all three.
Potential sensitive-data checks are heuristic and not exhaustive.

Reference: https://support.google.com/analytics/answer/11080067
Reference: https://support.google.com/analytics/answer/11242841

== Installation ==

1. Upload the campaign-link-inspector folder to wp-content/plugins, or install the ZIP.
2. Activate Campaign Link Inspector.
3. Open Tools > Campaign Links as an administrator.
4. Start the scan, review each batch, export if needed, and edit content manually.

== Frequently Asked Questions ==

= Does it change or visit my links? =

No. It reads saved content only. It never requests the link targets.

= Does it work without Google Analytics? =

Yes. It requires no Google account or Google API.

= Can a clean report guarantee correct tracking? =

No. Dynamic links, runtime tracking and the analytics platform are outside the scan.

= What does uninstalling remove? =

The plugin creates no database records or files at runtime. Removing the plugin
files is sufficient; manually downloaded CSV files remain wherever they were saved.

== Screenshots ==

1. Scan report under Tools > Campaign Links: each finding names the content item, the link position and a review hint. Query values are omitted from the report.

== Changelog ==

= 0.3.1 =
* The fact chips, "Scope, limits and privacy", the empty state, the confirmation and the scan progress strip share one width, so their right edges line up.

= 0.3.0 =
* New ring chart "Links in this batch": links without findings and links by their most serious group, with tooltips on hover and keyboard focus; selecting a part filters the table.
* Every finding shows a field matrix for utm_source, utm_medium, utm_campaign, utm_term and utm_content (set, empty, missing, to review). Only states are shown, never values.
* Filter field above the table with highlighted matches in titles and addresses, group chips with counts and the "/" shortcut.
* New "Scan progress" strip: one column per batch read on the page, colored by findings; selecting a column reads that batch again. Nothing is saved.
* Numbers count up, the empty state has an illustration and a batch without findings shows a short confirmation. With reduced motion everything appears at once.
* Addresses in the report break only after "/", "?", "&" or "=" and all have the same code style.
* The checks, the data that is read and the CSV export are unchanged.

= 0.2.0 =
* The report opens with summary tiles for the batch: content items, links, links with findings and incomplete scans.
* New chart "Findings by check" with the count per check; selecting a check filters the table.
* Every finding carries a short colored label of its check, followed by the full explanation.
* Clear empty, loading, success and error states with WordPress admin notices.
* Scope, limits and privacy are in an expandable section; the key facts are shown as short badges.
* On narrow screens the table turns into stacked cards and the buttons are at least 40 px high.
* The checks, the content that is read and the CSV export are unchanged.

= 0.1.1 =
* Changelog wording.

= 0.1.0 =
* First release: read-only checks of campaign links in posts and pages, batch report and local CSV export.
