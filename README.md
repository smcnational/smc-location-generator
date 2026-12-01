# SMC Locations

Adds a new location to an SMC multi-location site by cloning an existing location. It copies:

- **Pages:** the location's page tree, minus landing pages and nearby-city pages.
- **Location terms:** the `location_category` term with all its fields, and the location's `page_type` term.
- **Theme Builder templates:** the location's header, footer and sub page template, pointed at the new location, plus any section templates with the city in the title.
- **Menu:** the location's menu, with links pointed at the new pages.

The city name, phone, and address are swapped everywhere. Every run is logged, so it can be undone.

Requires Elementor Pro and the SMC `[location]` system (the `location_category` taxonomy with ACF fields). Everything lives under the **Locations** menu in the wp-admin sidebar. Adding locations also works with `wp smc location` in WP-CLI; both do the same thing, and each can undo the other's clones.

## Hours, social links and map

The plugin adds a **Hours, Social & Map** box to every location's edit screen, below the existing phone and address fields:
- **Hours:** Monday through Sunday, plus an optional note.
- **Social:** Facebook, Instagram, YouTube, TikTok, Yelp, Google Business Profile.
- **Map:** paste the Google Maps embed code (**Share > Embed a map > Copy HTML**).

The fields are defined in the plugin, so every site gets the same ones. Fill them in for each existing location once.

Show them anywhere with shortcodes. They work in Elementor's Shortcode widget, in a text widget, or as a dynamic tag, and show the current page's location, just like `[location]`:

| Shortcode | Shows |
|---|---|
| `[location_hours]` | Hours, formatted per **Locations > Settings** (see below) |
| `[location_hours style="table"]` | Override the layout for one spot: `lines`, `table` or `list` |
| `[location_hours group="no" days="full" show_closed="no"]` | Other one-off overrides |
| `[location_social]` | List of social links |
| `[location_url]` | Link to the location's main page (`/springfield/`), or the homepage on pages with no location. `path="services/"` links to a page under it. Use it for the Site Logo link or "Home" menu items |
| `[location_form]` | The location's embedded JotForm (or its booking form) |
| `[location_team]` | The location's doctors and team (see Team below) |
| `[location_reviews]` | The location's reviews (see Reviews below) |
| `[location_map]` | Google Map, at the height set in **Locations > Settings** |
| `[location_map height="300"]` | One map at a different height (optional; overrides the setting for that map only) |
| `[location field="hours_monday"]` | One value. Works with every field name: `hours_monday` to `hours_sunday`, `hours_note`, `facebook_url`, `instagram_url`, `youtube_url`, `tiktok_url`, `yelp_url`, `google_business_url` |

Add `location="springfield"` to any of them to show a specific location, for example on the corporate homepage or the Our Locations page.

**Social icons:** use Elementor's Social Icons widget. Add an icon for every network any location uses, and set each icon's link to a dynamic **Shortcode** tag, for example `[location field="facebook_url"]` or `[location field="instagram_url"]`. Icons with no link for the current location are removed automatically, so one widget works for every location. In the Elementor editor they're dimmed instead, so you can still edit them. Turn this off under **Locations > Settings** if needed.

**Email:** each location has an email field. `[location field="email"]` shows the address; `[location field="email_link"]` gives a `mailto:` link. For an "Email Us" button, set its **Link** to a dynamic **Shortcode** tag with `[location field="email_link"]`, and its **Text** to `[location field="email_label"]`. Each location can set its own button text on its edit screen; locations that leave it blank use the site default from **Locations > Settings** ("Email Us" unless changed). At a location with no email, the button is hidden automatically (dimmed in the Elementor editor). This works for any Button whose link comes from a location shortcode, and can be turned off under **Locations > Settings**. When cloning, email addresses are never altered by the city swap, and the new location keeps the copied email until you set its own.

**Embedded form:** each location has an **Embedded form** field for the JotForm shown on contact pages, popups and so on. Paste the form link, the form ID, or JotForm's embed code (**Publish > Embed**, iframe or script); it's saved as the form link. HIPAA (`hipaa.jotform.com`) and EU forms work too. Show it with `[location_form]` in a Shortcode widget.
- If a location's field is blank, `[location_form]` embeds its booking form instead. Add `fallback="no"` to turn that off.
- The frame resizes itself to fit the form, using JotForm's own script. The starting height, used only while loading, is set under **Locations > Settings** (600px by default), or per spot with `height="800"`.
- It uses the location of the page being viewed, so it works in popups and Theme Builder templates.

**Address:** `[location field="address"]` adjusts to where it's used:
- **On its own** (footer, contact page, a heading or icon list item): two lines, street, then city/state/zip.
- **Inside a sentence** (a paragraph, list item or heading with other text): one line, like "Located at 123 Main St, Springfield, ST 12345, Bright Smile Dental is...".

To force one or the other, add `format="inline"` or `format="lines"`. Always use `format="inline"` where the address can't contain HTML, such as Elementor's Google Maps widget address or a link title.

**Hours format:** set it once for the whole site under **Locations > Settings**:
- **Layout:** lines (`Mon - Wed: 9AM - 5PM`), a table, or a bulleted list.
- **Group days:** back-to-back days with the same hours share one line (`Mon - Wed`). Matching ignores capitalization and spacing, so `9am - 5pm` and `9AM - 5PM` group together.
- **Day names:** full, or short names you can edit per site (`Thurs`, `Tues`).
- **Between grouped days:** a hyphen by default, or something like ` to `.
- **Closed days:** show or hide days marked `Closed`. Days left blank are always hidden.
- **Bold day names:** on or off.

The settings page shows a live preview using one of the site's locations. Asterisks and notes work as typed: enter `9AM - 2PM*` for Friday and `*Admin Only` as the hours note.

**Map height:** set it once for the whole site under **Locations > Settings**. You can set a desktop height and an optional phone height, in pixels (`450`) or screen height (`60vh`).

The output has plain classes (`smc-location-hours`, `smc-location-social`, `smc-location-map`) for styling in the site's CSS.

**Note:** these shortcodes come from this plugin, so any site that uses them needs the plugin active.

## Updates

The plugin updates from its GitHub repository, like any plugin from WordPress.org: new versions show up under **Dashboard > Updates** and on the Plugins screen, with release notes under **View details**. **Locations > Settings > Updates** shows the installed and newest versions and has these options:
- **Channel:** Stable, or Beta (pre-releases too) for staging sites.
- **Automatic updates.**

The repository is public, so sites need no token or other setup. Two optional `wp-config.php` settings exist for special cases: `SMC_LOCATIONS_GITHUB_TOKEN` (if the repository is ever made private, or if a server with many sites hits GitHub's limit of 60 checks per hour per server) and `SMC_LOCATIONS_GITHUB_REPO` (to test with a different repository).

How to publish a release is in `RELEASING.md`.

## The location system

The plugin provides everything the location shortcodes and templates rely on, so a new site needs nothing besides the plugin (plus Elementor Pro for the templates):

- **Location Categories** and **Page Types** (the taxonomies used by the Theme Builder conditions). Registered only if the site doesn't already have them, for example through CPT UI.
- **`[location field="..."]` and `[current_slug]`**, with the same behavior as SMC's original WPCode snippet. `[location]` also accepts `location="slug"`.
- **The base location fields** (city and state, address, phone, phone link, booking button text, link and classes), using the same ACF field keys existing SMC sites use, so saved details carry over. ACF is optional: without it, details are edited under **Locations > All Locations > Edit**.

**Existing sites** keep working exactly as they are. **Locations > Settings > Location system** shows what each part comes from, and what can be cleaned up:
1. **WPCode "Shortcodes" snippet:** deactivate it under **Code Snippets**. The plugin's shortcodes already take priority.
2. **CPT UI taxonomies:** optional. Delete **location_category** and **page_type** under **CPT UI > Add/Edit Taxonomies**, and the plugin registers them instead. Deleting them in CPT UI removes only the definition; the categories, their details and page assignments stay.
3. **ACF field group:** click **Use built-in fields**. The site's group is deactivated (not deleted), and the plugin's fields take over. If the group has extra fields the plugin doesn't know, the panel lists them so you can keep the group instead.

## Install

**First install on a site:** upload `smc-location-generator.zip` under **Plugins > Add New > Upload Plugin** (download it from the latest release on GitHub), then activate it. From then on it updates itself (see Updates above).

With WP-CLI:

```bash
wp plugin install smc-location-generator.zip --activate
```

**Upgrading a site that has the older `smc-location-cloner` folder:** deactivate and delete **SMC Locations**, then install `smc-location-generator.zip`. Locations, reviews, brand settings and all other data are kept; only the plugin's files are replaced.

## Manage locations

**Locations > All Locations** lists every location on the site. For each one it shows the address, phone, how many days of hours are set, whether it has a map and social links, its main page with a page count, and when it was added. Anything missing is shown in red.

**Shortcode help:** every field on a location's Edit screen, and in the category editor, shows the shortcode that displays it, for example `[location field="phone_label"]` for the text and `[location field="phone_link"]` for the tap-to-call link. Click a shortcode to copy it. Review fields show the `[review]` shortcodes for Loop Item templates the same way.

Hover over a location for these links:
- **Edit:** one screen for everything about the location: name, address, city/state, phone (the tap-to-call link updates to match), booking button, hours, social links, and the map, with a preview. For any other fields a site has, there's a link to the regular category editor.
- **View:** opens the location's main page.
- **Edit page:** opens the main page in WordPress.
- **Delete:** shows exactly what will be removed, each group with its own checkbox. You have to type the location's name to confirm. The groups are:
  - **Pages:** moved to the Trash, so they can be restored.
  - **Theme Builder templates** used only by this location: moved to the Trash. Templates shared with other locations are kept and listed, so you can edit their conditions.
  - **The location's menu:** deleted.
  - **The location details** (address, phone, hours and so on) and its page type: deleted.

  Delete refuses to remove pages if the site's homepage is one of them. It also reminds you to set up redirects and update the store locator.

## Launch a location

The top of each location's **Edit** screen has a **Launch checklist**. Green is done, red has to be fixed before publishing, amber is worth a look but doesn't block, and blue is information.

- **Details:** address, city and state, phone, booking link, hours and map (red if missing). A cloned location's phone and booking link are also red if they're still the copied location's. Email and the Google Business Profile link are amber.
- **Team and reviews:** at least one published doctor (red). Team members and reviews are amber.
- **Pages:** the main page, which pages are still drafts or pending (these are what gets published), and for cloned locations any page or template that still mentions the old city (amber, since some mentions are on purpose).
- **Header, footer and menu:** a header and a footer template that show on the location's pages. Using the site-wide header or footer instead is amber. A menu named after the location is amber if missing.
- **Before launch:** the store locator is checked automatically on sites using WP Store Locator or Agile Store Locator; otherwise it's a checkbox. The location count text and a desktop and mobile review are checkboxes. Ticking one saves it right away.

When nothing is red, **Publish location** publishes every draft or pending page in the location's page tree, plus its draft Theme Builder templates, then clears the Elementor cache. Private and scheduled pages are left alone. **Undo publish** puts them back the way they were for 14 days afterwards.

**All Locations** has a **Launch** column: **Live**, **Ready**, or how many items are left.

From SSH: `wp smc location checklist springfield` shows the checklist, and `wp smc location publish springfield` publishes (same rules; tick the manual checks in wp-admin first).

## Yoast variables

Location details can go straight into Yoast SEO titles, meta descriptions and social titles as variables. Each page shows its own location's details, so cloned pages need no swapping, and editing a location updates every title that uses it.

| Variable | Example |
|---|---|
| `%%location_city%%` | Springfield |
| `%%location_state%%` | ST |
| `%%location_city_state%%` | Springfield, ST |
| `%%location_name%%` | the location's name |
| `%%location_phone%%` | 555-555-0100 |
| `%%location_address%%` | 123 Main St, Springfield, ST 12345 |
| `%%location_street%%` | 123 Main St |
| `%%location_zip%%` | 12345 |
| `%%location_email%%` | the location's email |

For example: `Dentist in %%location_city_state%% | %%sitename%%`. They also work in Yoast's default templates under **Yoast SEO > Settings > Content types > Pages**, so pages with no title of their own get their location's details too. Yoast's snippet preview and **Insert variable** list show them with the page's real values. They're empty on pages with no location. Focus keyphrases don't support variables (a Yoast limit), so those are still swapped by the clone as before. Each location's edit screen lists the variables (click to copy).

**Converting existing pages:** `wp smc location yoast-vars` lists every typed-in city, phone, address and so on in the locations' Yoast fields and what it would become. Nothing changes until you add `--apply`. Limit it to some locations with their slugs: `wp smc location yoast-vars springfield --apply`.

## Redirects

**Locations > Redirects** holds 301 redirects for deleted and moved location pages. Each one covers a page and everything under it: `/oldtown/` also catches `/oldtown/services/implants/`.

- **Deleting a location** adds one. The delete screen asks where to send visitors: another location (listed), the homepage, or any page. With **same page** on, `/oldtown/services/implants/` goes to `/springfield/services/implants/` if that page exists, otherwise the closest page above it, and finally `/springfield/`.
- **Changing a location page's URL** (its slug or parent, on a published page) adds one from the old URL to the new one, subpages included. Changing it back removes it, and older redirects that pointed at the old URL are updated so there are no chains.
- Redirects only apply when the old address would be a 404, so a real page at that address always wins (for example if the location comes back). The list says **Not in use** when that happens.
- Query strings are kept (`?utm_source=...`). Each redirect shows how many times it's been used.
- You can add or remove redirects by hand on the same screen, or with `wp smc location redirects`, `wp smc location redirects add /oldtown/ /springfield/` and `wp smc location redirects remove /oldtown/`.
- If the site also runs the Redirection plugin or Yoast Premium redirects, those go first; these catch the rest.

## Locations list

`[location_list]` replaces a store locator plugin on the Our Locations page. It shows every location as a card (name, address, phone, today's hours, and View Location, Directions and Book Online links) next to a map with a pin for each one.

- **Always current:** a location appears as soon as its main page is published (Publish location on the launch checklist) and disappears when it's deleted. Details come from the location, so there's nothing to add or update in a second place.
- **Map pins** come from each location's Google Map embed, so there's nothing extra to fill in. The map uses OpenStreetMap and needs no API key; its library (Leaflet) is bundled with the plugin. If some locations have no usable map embed, people who can edit pages see a note above the list naming them. Clicking a card shows it on the map and clicking a pin highlights its card.
- **Search:** typing a location's name, city, street or zip shows the matching locations. Any other city or zip is looked up and the locations are sorted by distance, with miles shown. **Use my location** does the same from the visitor's position.
- **Today's hours** are worked out in the visitor's browser, so they're right even when the page is cached.
- **Options:** `map="no"` for cards only (then `columns="1"` to `"4"`, default 3), `search="no"`, `hours="full"` or `"none"`, `button="View Office"`, `directions=""` or `book=""` to hide those links, `state="OH,IN"` to show only some states, `corporate="yes"` to include Corporate.
- Buttons use the site's Elementor button style and the map pins its primary color.

**Switching a site over:** replace the store locator's shortcode or widget on Our Locations with `[location_list]` in a Shortcode widget, check it, then deactivate the store locator plugin. Once `[location_list]` is on a published page, the launch checklist's store locator item turns green on its own.

## Schema

Every page of a location tells Google it belongs to a local business (**Dentist** by default), built from the location's details, so there's nothing extra to fill in:

- name (from a pattern in Settings, default `{brand} - {city}`), main page URL, phone (`+1-555-555-0100`), email
- address, map coordinates (from the Google Map embed), and opening hours (from the hours fields)
- Google Business Profile link (`hasMap`) and social links (`sameAs`)
- the logo, the main page's featured image, price range, the city it serves
- its published doctors, with job title, photo and profile link

All pages of a location share one business (`@id` is the main page URL + `#localbusiness`). With Yoast SEO it's added to Yoast's schema graph, linked to the site's organization as `parentOrganization`, and set as what each page is `about`. Without Yoast it's printed as its own JSON-LD. Corporate pages get Corporate's details only if Corporate has an address.

**Hours** like `9:00 AM - 5:00 PM`, `8am-5pm`, `7:30 - 4 PM`, `8 AM - 12 PM, 1 PM - 5 PM` and `Closed` are understood. Anything else (`By appointment`) is left out of the schema and flagged amber on the launch checklist.

**Settings** (Locations > Settings > Schema): turn it off, change the business type (Dentist, Medical clinic, Medical business, Local business), the name pattern (match the Google Business Profile names), and the price range.

Each location's edit screen shows its schema and links to Google's Rich Results Test for the live page. Reviews aren't included: Google doesn't show star ratings for a business's own reviews on its own site.

## Holiday closures

**Locations > Holidays** holds the days offices are closed or keep different hours. Each entry has a date (and optionally an end date for a range), a name, hours (blank = closed all day, or e.g. `9:00 AM - 12:00 PM`) and the locations it applies to (none ticked = all).

- **Add common holidays** fills in New Year's Day, Memorial Day, Independence Day, Labor Day, Thanksgiving and Christmas Day for a year (the day after Thanksgiving, Christmas Eve and New Year's Eve can be ticked too), for every location. Ones already on the list are skipped. Holidays stay on their real date; move one to the Friday or Monday by hand if the offices observe it then.
- `[location_closure_notice]` shows a notice in the 14 days before a closure and during it, and nothing the rest of the year: "Our Springfield office will be closed Thursday, November 26 for Thanksgiving." Change the window with `days="7"`, and the wording with `closed="..."` and `special="..."` using `{who}`, `{date}`, `{label}` and `{hours}`. On Corporate pages it says "Our offices" and shows closures that apply to every location.
  - **Look and wording:** set once for the whole site under **Locations > Holidays > Closure notice**, with a live preview: how many days ahead it shows, alignment, font (a global font from the Brand screen, which stays linked, or any Google font), weight and size, background, text color, border color and side (or none), border width, padding, corner radius, and the wording. Colors can be a global color (stays linked to the Brand colors) or a hex code. A single shortcode can still override any of them, e.g. `[location_closure_notice align="center" background="primary" color="#ffffff" border="none" padding="10 16" days="7"]`.
  - **Where to put it:** in each location's header template (and Corporate's), just below the navigation, in a container with no padding, so it appears on every page of that location.
- `[location_holidays]` lists the page's location's upcoming closures ("Thursday, November 26: closed for Thanksgiving"). `limit="5"`, `days="90"`. Shows nothing when there are none.
- `[location_list]` shows "Closed today (Thanksgiving)" or the holiday hours on the day.
- Each location's schema includes its holidays as special opening hours (`validFrom` / `validThrough`), which Google can show as holiday hours.
- The notice, the list and the locations list decide what to show in the visitor's browser, so they're right even on cached pages.
- Holidays are included in Export / Import (with Settings). Locations are matched by slug. **Remove past holidays** tidies the list.

## New Build (single-location sites)

A single-location site is a site with one location. **Locations > New Build** turns a template site's demo location into the client's practice in one step. For more offices later, use Add Location as usual.

**The template** needs one demo location (Locations > All Locations) with its details filled in, e.g. Springfield, ST, 555-555-0100, 123 Main St, and a demo practice name as its site title. The more the template's pages use `[location]` shortcodes, the less there is to swap, but typed-in demo text is swapped too.

**Intake:** practice name, domain, doctors (one per line, `Dr. Jane Lee, DDS`), city, state, phone, street, city/state/zip, email, booking link, embedded form, Google Map, URL slug, hours, social links and extra replacements. **Load from a file** fills the form from JSON with the same fields (a clone config works too).

**Preview** shows what changes and where, without changing anything. **Build the site** then:
- swaps the demo practice name, domain, email, city (including URL slugs), city and state, street, city/state/zip, zip and phone (every format) for the client's, across all pages, posts, Elementor templates, headers, footers, popups, menus and their Yoast fields. Media file paths are never touched.
- fills in the location's details and renames it (e.g. Springfield to Marion, `/springfield/` to `/marion/`), so every `[location]` shortcode shows the client's details.
- sets the site title, and the organization name in Yoast.
- adds the doctors to Locations > Team and drafts the demo team.
- sets the services the practice doesn't offer to draft and hides their menu items (see below).
- writes Yoast titles and descriptions from patterns (see below).
- lists anything that still shows demo text afterwards, with a link to fix it.

**Services:** every page under a page with the slug `services` (e.g. `/services/` or `/springfield/services/`) is listed as a checkbox, all ticked. Untick what the practice doesn't offer; unticking a service unticks the pages under it. Unticked services are set to draft and their menu items (and any under them) hidden. The preview lists pages that still link to a removed service, like a services grid on the homepage, so those links can be taken out. In a JSON file, `"services": ["Implants", "Veneers"]` lists the ones to keep (by title or slug).

**SEO patterns:** a title and description for the homepage, service pages and all other pages, e.g. `{service} in {city}, {state} {sep} {practice}`. Tokens are `{service}`/`{page}`, `{practice}`, `{city}`, `{state}`, `{city_state}`, `{phone}` and `{sep}`, saved as Yoast variables (`%%title%%`, `%%location_city%%`...) so they stay right when details change. The homepage and service patterns are set on each of those pages; the other-pages pattern becomes Yoast's default for pages, and pages' own titles are cleared so it applies. Blank keeps the template's. In JSON: `"seo": { "service_title": "...", "service_desc": "...", "home_title": "...", "home_desc": "...", "page_title": "...", "page_desc": "..." }`.

**Single-location sites:** pages with no location (services, blog, about...) use the site's only location for `[location]` shortcodes, the Yoast location variables and the schema. Sites with more than one location aren't affected.

**Undo the build** puts every changed item, the location, the site title and the team back exactly as the template had them. Backups are kept on each item. One build per site; undo to run it again.

From SSH: `wp smc location build client.json` (shows the preview, then asks) and `wp smc location build-undo`.

## Reviews

**Locations > Reviews** holds every review on the site. Each one has:
- The reviewer's name and the review text.
- A rating (1 to 5) and the review date.
- Its source (Google, Facebook, Yelp, Healthgrades, Zocdoc, Website or Other) and an optional link.
- One or more locations. Pick several for practice-wide reviews.

The list can be filtered by location, and **All Locations** shows each location's review count (or an **Add** link if it has none).

**Adding reviews**
- **One at a time:** Locations > Reviews > Add Review.
- **From the site's existing widgets:** **Locations > Import Reviews > Find reviews on this site** finds every Elementor Testimonial, Testimonial Carousel and Reviews widget, works out each one's location from its page or template, and imports the reviews in one click. The widgets themselves aren't changed.
- **From a spreadsheet:** upload a CSV on the same page. The format is shown there; only the review text is required.

Duplicates (same reviewer and text) are always skipped, so imports can be run again safely.

**Showing reviews**

The simple way is `[location_reviews]`, which shows reviews for the page's location, newest first, as cards with stars. Options:

| Option | Default | |
|---|---|---|
| `limit` | 6 | How many |
| `columns` | 3 | 1 to 4 (always 1 on phones) |
| `min_rating` | 1 | e.g. `5` for 5-star only |
| `order` | newest | or `random` |
| `words` | 0 | Shorten each review to this many words (0 = full) |
| `show_rating`, `show_source`, `show_date` | yes, yes, no | |
| `location` | page's location | a location slug, or `all` |

For a fully designed carousel or grid, use Elementor's **Loop Carousel** or **Loop Grid** with a Loop Item template. In the Loop Item, add the parts of the review with Elementor's dynamic tags, or with the `[review]` shortcode:

| Part | Dynamic tag | Or shortcode |
|---|---|---|
| Stars | Rating / Star Rating widget, value: **ACF Number > rating** | `[review field="stars"]` |
| Review text | Post Content widget, or **Post Excerpt** | `[review field="text"]`, shortened: `[review field="text" words="40"]` |
| Reviewer | Heading with **Post Title** | `[review field="name"]` |
| Source | **ACF Field > source** | `[review field="source"]` |
| Date | **Post Date** | `[review field="date"]` (`format="M j, Y"` for another format) |
| Link to the review | **ACF URL > review_link** | `[review field="link"]` |

`[review field="stars"]` uses gold stars; add `color="inherit"` to use the widget's text color instead. Set the widget's **Query ID** to one of these, and it shows the page's location's reviews automatically:
- `location_reviews`: newest first.
- `location_reviews_random`: random order.
- `location_reviews_5star`: 5-star only.

On Corporate pages (the main location on the site's homepage) and pages with no location, both ways show reviews from all locations, and `[location_reviews]` adds which office each review is for. Use `[review field="location"]` for that in a Loop Item, and `show_location="no"` to hide it.

New locations start with no reviews; they're never copied from another location. Deleting a location trashes the reviews that belong only to it.

**Bulk editing:** on **Locations > Reviews**, **Quick Edit** now has **Rating** and **Source**. To change many at once, tick them, choose **Edit** under Bulk actions and set Rating and/or Source (leave either on "No change").

**CSV template:** **Import Reviews > Download CSV template** gives a file with every column and two example rows using the site's own location slugs. Delete the examples, fill it in (Excel, Numbers or Google Sheets), save as CSV and import it.

## Brand

**Locations > Brand** sets the site's logo, favicon, colors, fonts, text styles and buttons on one screen. It edits Elementor's own **Site Settings**, not a separate copy, so the two always match, and every widget set to a global color or font updates site-wide.

- **Logo and favicon:** pick from the Media Library. The logo feeds Elementor's **Site Logo** widget and the theme. A header that uses a plain Image widget for its logo needs that widget switched to Site Logo (or changed by hand). Favicons should be square, at least 512 by 512 pixels.
- **Mobile logo:** optional. On phones (or phones and tablets, your choice, using Elementor's breakpoints) it replaces the logo automatically in Elementor's Site Logo widget, in any Image widget showing the site logo, and in `[brand_logo]`. The browser downloads only the logo it shows, so there's no need for two logo widgets with hide-on-mobile. `[brand_logo]` shows the logo linked to the homepage (`link="none"` for no link, `width="220"` for a maximum width).
- **Colors:** the four global colors (Primary, Secondary, Text, Accent) plus any custom colors, with color pickers. Rename them, add more, or remove custom ones. Values are hex codes; rgb/rgba also work.
- **Fonts:** the font and weight for each global font. The list comes from Elementor (Google Fonts, system fonts, custom fonts) with a live preview. Sizes, line height and spacing stay as set in Elementor.
- **Typography:** Elementor's default styles for body text, H1 to H6 and buttons (Site Settings > Typography). Each can be **Default**, **Global** (linked to one of the global fonts, like picking it in Elementor), or **Custom** with font, weight, size for desktop, tablet and mobile, line height and case. Body and heading colors can be a global color (stays linked) or a hex code. Also link and link hover colors. Widgets with their own style keep it.
- **Buttons:** the default look of Elementor Button widgets (Site Settings > Buttons), which also covers the buttons in `[location_team]` and `[location_list]`: background, text color and border, each with a hover color, border style and width, corner radius and padding (desktop, tablet, mobile). Spacing is written like CSS: `14 28` is 14px top and bottom, 28px left and right. There's a live preview. The button font is the Buttons row under Typography.
- These are Elementor's settings. Astra's own buttons and headings (Customizer) aren't changed.
- **Restore:** every save keeps the previous version of all of the above (the last 10 saves), each with color swatches. **Restore** puts one back. Versions saved before typography and buttons were added restore only the logo, favicon, colors and fonts.

**Name and year shortcodes:** `[current_year]` is this year, for copyright lines (`© [current_year] [brand_name]`). `[site_name]` is the Site Title (Settings > General). `[brand_name]` is the organization name set in Yoast SEO (the name the schema uses), or the Site Title if there isn't one. Both work inside a sentence in a Text Editor widget: `Welcome to [site_name], serving families since 1998.` In a Heading widget, use the **Shortcode** dynamic tag.

## Export / Import

**Locations > Export / Import** moves a site's location data to another site in one file: staging to live, or into a new client site built from the starter template.

**Export:** tick what to include, then click **Download export file**:
- **Locations:** every detail (address, phone, email, hours, social, map, forms, booking button).
- **Reviews:** with their locations.
- **Brand:** logo, mobile logo and favicon, with the image files included, plus the colors and fonts.
- **Settings:** hours format, heights, button text and so on.

**Import:** upload the file. Before anything changes, you see what's in it and what it will do: which locations are new and which already exist, how many reviews are new, and the brand's colors and fonts. Untick anything you don't want, then click **Import**.
- **Locations** are matched by their slug. An existing location is updated in place (or left alone if you choose), so its ID stays the same and templates and reviews pointing at it keep working.
- **Reviews** are never duplicated. A review already on the site gets the file's locations added to it.
- **Brand** replaces the logo, favicon, colors and fonts. The previous brand is kept under **Brand > Restore**. Images already imported once are reused, not uploaded again.

Pages, Theme Builder templates and menus aren't included; those move with the site itself (or come from Add Location).

From WP-CLI:

```bash
wp smc location export                                   # everything, to smc-locations-<site>-<date>.json
wp smc location export --sections=locations,reviews
wp smc location import smc-locations-staging-2026-09-28.json --dry-run
wp smc location import site.json --sections=brand --yes
wp smc location import site.json --keep-existing          # only add new locations
```

## Team

**Locations > Team** holds every doctor and team member. Each person has:
- A name, a photo (the **Photo** box on the right) and a bio.
- **Shows as** Doctor or Team member, a job title, and credentials, which are shown after the name ("Jane Lee, DDS").
- One or more locations, and an **Order** (under Page Attributes; lower numbers show first).

The list shows photos and can be filtered by location and by doctors or team. **All Locations** shows each location's team count (or **Add**).

**Showing the team**
- `[location_team type="doctors"]` for the Meet the Doctors page, and `[location_team type="team"]` for Meet the Team. Leave `type` out to show everyone.
- Options: `columns` (1 to 4, default 3), `bio="short|full|none"` (short is `words="40"`), `shape="circle"` for round photos, `limit`, and `location="springfield"` or `location="all"`.
- For a fully designed layout, use a **Loop Grid** or **Loop Carousel** with **Query ID** `location_doctors`, `location_staff` or `location_team`. In the Loop Item, use dynamic tags (Featured Image for the photo, Post Title, Post Content, ACF fields `job_title` and `credentials`) or `[team field="..."]` with `name`, `name_credentials`, `title`, `credentials`, `type`, `bio` (`words="30"`), `photo` or `photo_url`.

**Menu anchors:** every profile has an anchor, so a menu item or button can jump straight to it, for example `/springfield/meet-the-doctors/#dr-jane-lee`. By default it's the name as a slug (`dr-jane-lee`); set **Menu anchor** on the person to change it. The Team list shows each anchor (click to copy). `[location_team]` adds the anchors automatically. In a Loop Item, add Elementor's **Menu Anchor** widget at the top of the card with `[team field="anchor_id"]` as the ID (it outputs just the text, e.g. `dr-jane-lee`). Don't use `[team field="anchor"]` there: that one outputs a full tag and is only for a plain Shortcode widget. Elementor's CSS ID field (Advanced tab) doesn't run shortcodes, so it won't work there.

The page stops 120px above the profile so a sticky header doesn't cover it; change that with `offset="90"` on `[location_team]` or `[team field="anchor"]`. The Menu Anchor widget ignores that offset, so for it add `.elementor-menu-anchor { scroll-margin-top: 120px; }` to Site Settings > Custom CSS.

**Short bio:** each person has a **Short bio** for the location homepage and other doctor cards, separate from the full bio on Meet the Doctors. Use `[team field="short_bio"]` in a Loop Item (or the ACF field `short_bio`). `[location_team]` uses it by default (`bio="short"`); `bio="full"` shows the full bio. If Short bio is blank, the first 40 words of the full bio are used (`words="30"` to change that). It's included in Export / Import.

**Doctor buttons on the location homepage:** link each doctor straight to their profile on the location's Meet the Doctors page (`/springfield/meet-the-doctors/#dr-jane-lee`).
- In a Loop Item (Query ID `location_doctors`), add a Button and set its **Link** to the **Shortcode** dynamic tag with `[team field="profile_url"]`. For a plain text link, use `[team field="profile_link" text="Read Bio"]` in a Shortcode widget.
- Or without a Loop: `[location_team type="doctors" bio="none" button="Read Bio"]`. The button uses the site's Elementor button style.
- The page is found automatically: the location's page whose slug has "doctors" (or "dentists", "providers") in it, preferring one with "meet". Team members link to the page with "team" or "staff". If it picks the wrong page, add `page="our-doctors"` (the page's slug).
- On Corporate pages it uses Corporate's own doctors page if there is one, otherwise the doctor's first location's. If there's no doctors page at all, the button is hidden.

**Corporate:** on Corporate pages (the main location on the homepage) everything shows every location's doctors and team, each person once even if they work at several offices. `[location_team]` adds the offices under each person's title there (`show_location="no"` to hide, `"yes"` to show it everywhere); in a Loop Item use `[team field="locations"]`, or `link="yes"` to link each office to its location page. Don't tick Corporate on team members or reviews; it isn't offered and isn't needed. A location counts as Corporate if its name or slug is `corporate`.

Everything follows the page's location, so the Meet the Doctors and Meet the Team pages work for every location, including new clones. New locations start with no team; people are never copied from another location. Someone who works at two offices is added once, with both locations ticked. Deleting a location trashes the people who work only there. The team (with photos) is included in **Export / Import**, and **Scan** flags headings and profile boxes that still have a saved team member's name typed in.

## Guide

**Locations > Guide** explains the plugin inside wp-admin: which path to take (New Build, Add Location), launching, building a template, every shortcode and Loop query ID (click to copy), Yoast variables, team, reviews, holidays, brand, redirects and WP-CLI. It has a search box, and the Plugins screen links to it.

## Launch audit

**Locations > Scan** also runs a **launch audit**: is this site ready to go live for its client? Findings are sorted into **Launch blockers**, **Should fix** and **Optional**, each with where it is (links straight to the page, template, menu or image) and how to fix it. **Ignore** hides a finding that's intended; **Show ignored** brings them back.

**Template leftovers** (on sites cloned from a template):
- The template's demo practice name, city, street, phone (any format), email, domain and doctors, anywhere: pages, templates, menus, Yoast fields and image alt text. Add other template text to look for (a neighborhood, a demo testimonial's name) under **Other template text to look for**.
- Placeholder text: lorem ipsum, "Dr. Name", "Practice Name", "Your City", `XXX-XXX-XXXX`, `123-456-7890`, `[Insert ...]`, TBD/TODO, `info@example.com`, fictional 555-01xx numbers, "coming soon".
- Links and images pointing at the template's domain or another `smcnational.com` staging site (a blocker), and links using this site's own full staging address (optional; they need changing at the domain switch).
- The template's photos still on pages. **Keep for clients** marks a generic image (an icon, a pattern) so it isn't flagged again; it's also a checkbox on each image in the Media Library. Set it on the template so every clone skips those images.
- The template's logo, mobile logo, favicon and global colors, and its JotForms (in the locations' form fields or on pages).
- WordPress's Sample Page, Hello world! post and "Just another WordPress site" tagline.

**Launch checks:** "Discourage search engines" on (fine on staging, a blocker at launch), pages set to noindex in Yoast (a blocker for the homepage), no Google Tag Manager / Analytics / CallRail code found, no privacy policy or still WordPress's starter text, no accessibility page, pages without a meta description and no default, duplicate SEO titles, pages with no H1 or more than one, images on pages without alt text or over 500 KB.

**The template baseline** makes the leftover checks possible. On the **template** site, click **Save this site as the template baseline** on the Scan screen: it records the demo details, logo, mobile logo, favicon, colors, JotForms and every photo. It's saved with the site, so every clone carries it. On the template itself leftover checks are skipped. New Build saves a baseline automatically if the site doesn't have one.

## Scan for typed-in details

**Locations > Scan** finds location details that are typed into Elementor templates and pages instead of coming from the shortcodes:
- Phone numbers, including `tel:` links.
- Street addresses.
- The location's city and state typed in, like "Springfield, MA" or "Springfield, Massachusetts" (use `[location field="city_state"]`). Followed by a zip, it's reported as the address. Neighboring towns like "West Springfield, MA" and the city name on its own aren't flagged.
- Hours.
- Social profile links.
- Google Maps, both embedded iframes and Elementor's Google Maps widget.
- Booking form links.
- Emails and `mailto:` links, and embedded JotForms.
- Team profiles typed into widgets, and reviews typed into testimonial widgets.
- The site name or organization name typed into text (use `[site_name]` or `[brand_name]`). Web addresses and emails like `brightsmiledental.com` are ignored.
- The logo picked into an Image widget from the Media Library (use the Site Logo widget or `[brand_logo]`, so it follows the Brand screen).
- Holiday closures typed into a page, like "Closed Thanksgiving" or "Holiday hours" (add them under Locations > Holidays instead).
- Copyright lines with a typed year, like "© 2025" (use `[current_year]`).
- On pages: phone numbers, addresses and "City, ST" typed into Yoast SEO titles and descriptions (use the Yoast location variables, or `wp smc location yoast-vars`).

Each result shows the template or page, where it displays (for example "Springfield" or "Whole site"), what was found, the widget it's in, and the shortcode to replace it with. Templates are listed first, since fixing one header or footer covers every page that uses it.

Settings controlled by an Elementor dynamic tag are skipped, and so is anything already using one of the plugin's shortcodes. Image file names and alt text aren't checked. Run it again after fixing things; it's done when it says "Nothing found."

From WP-CLI: `wp smc location scan`, with `--templates-only`, `--pages-only`, or `--format=csv > typed-in.csv` for a spreadsheet.

**Applying fixes without Elementor:** results that can be fixed automatically have an **Apply** button, and **Apply all** at the top fixes every one of them at once. That covers phone numbers, emails, booking links, social links, city and state, the site name, copyright years and Yoast fields. Where the text is decides how:
- Text Editor and Shortcode widgets (and pages without Elementor): the shortcode goes into the text, e.g. `Call [location field="phone_label"]`, and `tel:`/`mailto:` links inside it become `[location field="phone_link"]`/`[location field="email_link"]`.
- Links (buttons, icons, social icons, icon lists): the link gets Elementor's Shortcode dynamic tag with the right field.
- Other text (headings, button text, icon list items...): the setting gets the Shortcode dynamic tag holding the text with the shortcode in it, so the rest of the wording stays. The typed text stays underneath as a fallback.
- A value that belongs to a different location than the page gets `location="slug"`. Templates don't, so they follow the page they're shown on.
- HTML widgets don't run shortcodes, and addresses, hours, maps, forms, team, reviews, logos and holidays need a person, so those say **In Elementor**.

Every item Scan changes is backed up first. **Undo all fixes** puts them all back; **Keep them** drops the backups. After fixing, the scan runs again, so what's listed is what's left.

## Add a location (wp-admin)

Go to **Locations > Add Location**. Only administrators can see the Locations menu.

1. **Copy from:** pick the existing location that's most similar to the new one.
2. **New location:** enter the city, phone, street address, city/state/zip, and booking form link. The copied location's values are swapped out automatically.
3. **Hours, social links and map:** each blank field shows the copied location's value in grey and keeps it. Paste the new office's Google Maps embed code. The copied location's map is never carried over.
4. **More options** (optional): extra replacements for text typed into the copied pages, like neighborhood names or a doctor mentioned in the page copy (`Downtown Oldtown => Downtown Springfield`). Doctor and team profiles come from **Locations > Team** and aren't copied, the URL slug, page status, pages to skip, and text that must never change.
5. **Preview.** The preview shows every page, template, menu, and location field that will be created, plus anything to check. Nothing is created yet.
6. **Create location.** It takes up to a minute. When it's done you get links to the new pages and a to-do list of what to finish by hand.

The **Previous clones** list at the bottom has an **Undo** button for each clone, which removes everything that clone created.

## Add a location (WP-CLI)

```bash
wp smc location sources                      # 1. see which locations exist
wp smc location init springfield Shelbyville  # 2. write shelbyville.json, based on Springfield
nano shelbyville.json                        # 3. fill in every CHANGE_ME
wp smc location clone shelbyville.json       # 4. review the plan, answer y
```

The `clone` command shows the full plan first: the location details, terms, templates, menu, pages, and any warnings. Nothing is created until you confirm. Add `--dry-run` to only see the plan.

New pages are created as **drafts**. Review them, then publish.

## Config

`init` writes this for you:

```json
{
  "source": "springfield",
  "city": "Shelbyville",
  "state": "ST",
  "phone": "555-555-0199",
  "street": "456 Oak Ave",
  "city_state_zip": "Shelbyville, ST 12345",
  "booking_link": "https://form.jotform.com/...",
  "map": "<iframe src=\"https://www.google.com/maps/embed?pb=...\" ...></iframe>",
  "hours": {
    "monday": "8:00 AM - 5:00 PM",
    "saturday": "Closed",
    "note": "Evening appointments on request"
  },
  "social": {
    "facebook": "https://facebook.com/...",
    "google": "https://g.page/..."
  },
  "replace": {}
}
```

You only enter the new office's details. The current values (Springfield's phone, street, city/state/zip) are read from the source location's fields and swapped automatically, in every format:
- **Phone:** `(555) 555-0100`, `555-555-0100`, `tel:` links, and so on.
- **Address:** with or without the `<br>`.

**Optional keys**

| Key | Default | What it does |
|---|---|---|
| `hours` | copied | `monday` to `sunday`, plus `note`. Days left out or blank keep the copied location's hours; `"none"` clears one |
| `email` | copied | The new office's email. Left out, the copied location's email is kept (with a warning) |
| `email_label` | copied | Email button text. Blank keeps the copied text; `"none"` falls back to the site default |
| `form` | copied | The JotForm for `[location_form]`: link, ID or embed code. Left out, the copied location's form is kept (with a warning), or the booking form is used if it has none |
| `social` | copied | `facebook`, `instagram`, `youtube`, `tiktok`, `yelp`, `google`. Blank keeps the copied link; `"none"` removes it |
| `map` | empty | Google Maps embed code or embed URL. Never copied from the source location |
| `replace` | `{}` | Extra `"old": "new"` swaps for location-specific text typed into pages: `"Downtown Oldtown": "Downtown Springfield"` |
| `slug` | city, slugified | URL slug for the new location |
| `status` | `draft` | Status for new pages |
| `exclude` | `["lp", "services/dentist-*"]` | Pages to skip, matched by slug or path under the location. Wildcards allowed. Setting this replaces the default list. |
| `fields` | `{}` | Override any location field directly, e.g. `{"booking_label": "Request Appointment"}` |
| `protect` | `[]` | Strings that must never be swapped (e.g. `"Springfield Ave"` if the source city is also a street name) |
| `leftover_check` | `[]` | Extra strings to warn about if they survive the swap |
| `taxonomies` | `["location_category", "page_type"]` | Taxonomies whose location-specific terms get cloned |
| `yoast` | `{}` | Yoast title/description overrides by page slug (`_parent` for the location's main page). Supports `{city}` and `{state}`. Without this, Yoast data is copied with the city swapped. |

## Undo

```bash
wp smc location list                # clones that can be undone
wp smc location undo shelbyville         # deletes the pages, templates, menu and terms it created
```

`undo` removes only what the clone created. Nothing else on the site is touched. It warns if any of those items were edited or published since the clone. If a clone fails partway, `undo` removes whatever it had already created.

## Per-site defaults

To change the defaults for one site (for example, a site whose landing pages live under `offers/`), add this to its snippets:

```php
add_filter( 'smc_location_cloner_defaults', function ( $d ) {
	$d['exclude'] = [ 'offers', 'services/dentist-*' ];
	return $d;
} );
```

## After cloning (manual)

- Swap the doctors and team, their photos, and any local landmark images.
- Add the location to the store locator on the Our Locations page (not needed on sites using `[location_list]`).
- Update any "X Locations" text, like the homepage title.
- Create the location's JotForm, if you haven't yet, and set `booking_link`.
- Write the location's nearby-city pages. These are excluded from the clone on purpose.
- Add links from the corporate header or menu, if the site has one.
- Work through the **Launch checklist** on the location's edit screen, then click **Publish location**.

## Warnings you might see

- **`still contains "Springfield": ...`** Something with the old city survived the swap. The snippet shows where. Add it to `replace`, or fix it after cloning. Image filenames are never changed, but the image itself may be location-specific.
- **`links to excluded page ... (will 404)`** A cloned page links to a page that was skipped. Remove the link after cloning.
- **`has no location term`** `[location]` shortcodes on that page will be empty. That's usually fine for container pages.
- **`matched by name only; its display conditions were not copied`** A template has the city in its title but isn't tied to the location's terms. Check its conditions in **Templates > Theme Builder**.

## Troubleshooting

- **`Could not read ...json`:** JSON syntax error. Run `python3 -m json.tool shelbyville.json` to find the line.
- **`Failed to get current SQL modes ... mariadb`:** only affects `wp db` commands, not this tool. Fix: `mkdir -p ~/bin && ln -s "$(which mysql)" ~/bin/mariadb && ln -s "$(which mysqldump)" ~/bin/mariadb-dump`, then add `~/bin` to `PATH`.
- **Create times out in wp-admin:** the host's PHP time limit is too low for a large location. Use the WP-CLI command for that site, then undo or manage it from either place.
- **Iframes or scripts missing from cloned pages:** the user running the clone needs the `unfiltered_html` capability. Single-site administrators have it; on multisite, only super admins do.
- **An email button opens the website instead of an email:** the link was set to `[location field="email"]` (the plain address) instead of `[location field="email_link"]`. Elementor treats a plain address as a web address. The plugin now corrects this automatically, but `email_link` is the right field for links.
- **The header or footer still shows another location:** open **Templates > Theme Builder** and re-save any template's conditions. That rebuilds Elementor's conditions cache.
