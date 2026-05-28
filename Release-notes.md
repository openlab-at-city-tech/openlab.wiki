## Summer 2026
* Manage migration to openlab-module-builder - See steps at https://redmine.citytech.cuny.edu/issues/3690
  * Be sure to run `git submodule init && git submodule update`
  * You'll need a cache flush after running the update script

## Summer 2025
* Resources - https://redmine.citytech.cuny.edu/issues/3537
  * Create page Resources, slug 'resources', no content, no page template
  * Convert 'Department Resources' to 'Resources'. Change slug to 'resource'
  * Retag everything with 'College Resource' with 'Resources'. Delete 'College Resource' badge.

## January 2024
* `wp eval '$new_field_id = xprofile_insert_field( [ "field_group_id" => 1, "type" => "textbox", "name" => "Bluesky" ] ); bp_xprofile_update_field_meta( $new_field_id, "social_media_field_type", "bluesky" );'`

## 1.7.78 (Summer 2024)


## 1.7.73 (January 2024)
* Network-activate bp-classic
* Activate bp-avatar-on-register on main site
* Add distributor settings:
```php
define( 'OPENLAB_DISTRIBUTOR_KEY', '4a154eba03ca2e90b34c08eb65049f8f' );
define( 'OPENLAB_DISTRIBUTOR_EMAIL', 'boone@hardg.com' );
```

## 1.7.69 (Summer 2023)
* `git submodule update` (for openlab-import-export)
* Removing top-level calendar: http://redmine.citytech.cuny.edu/issues/3165
    1. Dashboard > Appearance > Menus > About, remove item
    2. Dashboard > Pages, trash 'OpenLab Calendar' and 'OpenLab Calendar: Upcoming'
* Network activate simple-mathjax
* Define WWPE_ENDPOINT_URL in env.php https://mathdev.citytech.cuny.edu/renderer/render-api/
* Run schema installation for openlab-connections: `wp eval "\OpenLab\Connections\Schema::create_tables(); \OpenLab\Connections\Schema::create_emails();"`
* Delete old social media fields:
  `wp bp xprofile field delete 51 --delete-data &&
wp bp xprofile field delete 198 --delete-data &&
wp bp xprofile field delete 212 --delete-data &&
wp bp xprofile field delete 58 --delete-data &&
wp bp xprofile field delete 204 --delete-data &&
wp bp xprofile field delete 218 --delete-data`
* Run setup script for social media fields: http://redmine.citytech.cuny.edu/attachments/download/3771/openlab-social-media-fields.php
* For each profile field group, move Pronouns to the top
* Setup for template picker
  * Manually create General and 'General: x' Template Categories for each group type. Be sure to associate with proper group types.
* Flush rewrite rules - Connections, Site Template Picker


## 1.7.65 (November 2022)
* Enable themes http://redmine.citytech.cuny.edu/issues/3104#change-22047

## 1.7.64 (October 2022)
* See http://redmine.citytech.cuny.edu/issues/3095#change-21938

## 1.7.62 (Summer 2022)
* Create database table for group membership privacy: CREATE TABLE `wp_private_membership` ( `user_id` bigint(20) UNSIGNED NOT NULL, `group_id` bigint(20) UNSIGNED NOT NULL );
* Network activate openlab-oembed-comments, openlab-rich-text-comments
* Run bp_member_type migration script from http://redmine.citytech.cuny.edu/issues/3029#change-21606
* Set 'Account Type' registration field as non-required #3029
* Migrate bp_email posts from openlabdev.org to production site
* git submodule update (for openlab-badges) BUT BEFORE DOING THIS CHECK WEBWORK!!

## 1.7.58 (January 2022)
* After release
  * Network-activate Classic Widgets

## 1.7.53 (Summer 2021)
* *BEFORE RELEASE* - Deactivate wp-pro-quiz using http://redmine.citytech.cuny.edu/issues/2937#note-11
* Network activate openlab-favorites and run `wp ol-favorites database install`
* `git submodule update` for openlab-import-export

## 1.7.44 (Summer 2020)
* `git submodule init` for openlab-badges, then ensure it's stayed activated
* Run `openlab-fill-group-blog-public.php` for http://redmine.citytech.cuny.edu/issues/2738 'Open' filter
* Create badges as per spec, and set order
* Define `OUTOFTHEBOX_PURCHASEID` and cache constants in env.php

## 1.7.43 (Jun 2020)
* Add `WONDERPLUGIN_GALLERY_LICENSE_KEY` to env.php

## 1.7.38 (Jan 2020)
* Run bbPress repair tools
* Run my own bbPress repair tool http://redmine.citytech.cuny.edu/issues/2660#note-7
* Network-enable Twenty Twenty

## 1.7.36 (Nov 2019)
* Run add-to-group email type setup script - see #2298
* Network-activate Gutenberg redmine.citytech.cuny.edu/issues/2636

## 1.7.34 (August 2019)
* Flush rewrites on all sites: `wp site list --field=url | xargs -n1 -I % wp --url=% rewrite flush`
* Network-enable themes: Koji, Hamilton

## 1.7.33 (June 2019)
* At https://openlab.citytech.cuny.edu/wp-admin/network/admin.php?page=openlab-badges, enter short names. See http://redmine.citytech.cuny.edu/issues/2533#note-2, http://redmine.citytech.cuny.edu/issues/2543
* Network-enable Twenty Nineteen

## 1.7.29 (Feb 2019)
* Create Pronouns field http://redmine.citytech.cuny.edu/issues/2456 - must be created for Student, Faculty, Staff sections
* Run script to backfill portfolio settings http://redmine.citytech.cuny.edu/issues/2497#note-8

## 1.7.28 (Jan 2019)
* Network-activate Classic Editor, and ensure proper settings on Network Dashboard
* Create FYLC badge http://redmine.citytech.cuny.edu/issues/2471#change-16774
* Run wp-cli migration scripts for group subscriptions, and ensure that logging is enabled

## 1.7.25 (Oct 2018)
* Back up groupmeta, xprofile, usermeta tables
* Run migration tools for academic units
* Change profile field 'Office' to 'Office Location' (Faculty & Staff)

## 1.7.23 (Summer 2018)
* OpenLab Badges
    * Activate plugin
    * Create OER badge, based on info available on openlabdev.org

## 1.7.20 (Apr 2018)
* Network-enable OpenLab Twenty Sixteen theme

## 1.7.18 (Feb 2018)

* Run openlab-files-email-type script from openlabdev.org to create email
* For each email type, ensure that it has the proper "do not reply" notice

## 1.7.16 (Jan 2018)

* verify HTML email settings

## 1.7.14

* Run openlab-primary-faculty.php wp-cli script
* Ensure that H5P plugin is visible only on bio-oer 2088

## 1.7.13

* Set GRAVITYPERKS_LICENSE_KEY #2136

## 1.7.12 (Summer 2017)

* 'Phone' field in Faculty and Staff xprofile groups should be changed to 'Work Phone'

## 1.7.3

_Project/Club Category Sorting: see ticket [#1937](http://redmine.citytech.cuny.edu/issues/1937)_

1. Make sure that Category Order and Taxonomy Terms Order is already activated (on OpenLab only, not network)

2. If it was not initially active, after activation, go to Settings -> Taxonomy Terms Order, and configure the following:
   1. "Minimum Level to use this plugin" to "Administrator"
   2. "Auto Sort" to "On"
   3. "Admin Sort" checkbox checked

3. After checking activation/activation, go to Group Categories -> Sort Group Categories; using the drag n' drop interface, arrange the order of the categories as follows:
  1. Academic
  2. College
  3. Community
  4. Coursework
  5. Curriculum
  6. Faculty
  7. Pedagogy
  8. Research
  9. Resource
  10. Service
  11. Social
  12. Staff
  13. Student

4. After setting this order, scroll to the bottom of the page and click the "Update" button towards the bottom left

5. The update process runs asynchronously and will display an success message once complete

_**Note:** This order matches the current order on Dev Org, which is alphabetical. However, this order may change in the future, so these release notes can serve as a guide for making such updates._

***

_Footer Accessibility Message: see ticket [#1935](http://redmine.citytech.cuny.edu/issues/1935)_

_**Note: This functionality will not go live immediately after the 1.7.2 release, however these notes will serve as a guide once the proper help content is ready. The accessibility message will only show if a corresponding help post is assigned.**_

1. Go to Help->Footer Links

2. In the input box "Link for Accessibility Info:", begin typing the name of the Help post the accessibility link will direct to; this is an autocomplete field, so after a few letters you should receive a list of help posts to select

3. After selecting the correct help post, click "Update Footer Links"

4. If you need to remove the help post for some reason - and by extension hide the accessibility message - simply delete all of the contents in the "Link for Accessibility Info:" input box and click "Update Footer Links"

***

## 1.7.1
* Network enable Twenty Sixteen theme

* On the OpenLab admin (not network):
  1. Activate BP Customizable Group Categories (BPCGC)

* After BPCGC activation, go to 'Group Categories':  
_When adding a category, use the 'Category Groups' check boxes to select the appropriate Group; these check boxes should be located directly below the Category description field_

  1. Add the following categories to both Clubs and Projects: 
    1. College
    2. Community
    4. Service
    5. Student
    6. Faculty
    7. Staff
  
  2. Add the following categories to Projects _only_:
    1. Coursework
    2. Pedagogy
    3. Curriculum
    4. Resource
    5. Research  
  _**Note: on Dev Org I had some issues creating 'Research' - I ended up having to use the slug 'reasearchproj', as it appears 'research' is already taken somewhere in the DB; this may not be the case on live, but mentioning it anyway. FYI: using that slug will not affect any of the display elements for the Research term**_

  3. Add the following categories to Clubs _only_:
    1. Academic
    2. Social
  
## 1.7
* Network enable "Hemingway" theme
* On the OpenLab admin (not network):
  1. Activate Event Organiser
  2. Activate Buddypress Event Organiser

* In the OpenLab admin (not network), under Appearance -> Menus:
  1. Select the About (About Menu)
  2. From the 'Pages' box, check off 'OpenLab Calendar' and click 'Add to Menu'
  3. Drag 'OpenLab Calendar' up so it's between 'Credits' and 'Contact Us'
  4. Click 'Save Menu'

## 1.6.5
* Create 'search' Help page

## 1.6.4
* Run grunt and commit concatenated files
* Bump OL_VERSION in wp-config.php
* Add expires declarations for CSS and JS assets in .htaccess http://107.21.232.208/redmine/issues/1714#note-3

## 1.6.1
* For Faculty and Staff, create Github and CUNY Academic Commons profile fields. For Students, create Github field. http://openlab.citytech.cuny.edu/redmine/issues/1698#change-11720
* At https://openlab.citytech.cuny.edu/wp-admin/post.php?post=2760&action=edit, add images for Destry and Tyler (see Downloads folder) http://openlab.citytech.cuny.edu/redmine/issues/1701

## 1.6
* Theme switchover setup https://docs.google.com/document/d/19heKfXLD2OAFiSzaSBP3FnClVOZPRyPETsoXEbvy3YU/edit?usp=sharing_eid
* Remove "link" etc from social media xprofile fields http://openlab.citytech.cuny.edu/redmine/issues/1571

## 1.5.6
* Add a Google Scholar field to user profiles (Student, Faculty, and Staff)
* Delete the Delicious and FriendFeed fields (Student, Faculty, and Staff)

## 1.5.5
* Add 'Biomedical Informatics' and 'Professional and Technical Writing' to Student and Faculty major/department field dropdowns

## 1.5.4
* Change 'Advertising...' Department xprofile option to 'Communication Design'
* Replace instances of 'Advertising Design and Graphic Arts' in xprofile table with 'Communication Design'
* Replace instances of 'Advertising Design and Graphic Arts' in groupmeta table with 'Communication Design' (meta_key = 'wds_departments')
* Under "Student" xprofile fields, move 'Major' to the top of the list.

## 1.5.3
* Add 'Non-City Tech' to Account Type xprofile options
* Add 'Non-City Tech' xprofile field group
* Add 'Email Address' to new xprofile field group

## 1.5
* Run 'Update Network' script in the WP dashboard
* Ensure that last_activity BP script has run correctly
* Network activate DLBlock plugin
* Run dlblock migration tool (wp-admin/?dlblock_network_migrate=1). **BACK UP THIS DATA FIRST BECAUSE THE MIGRATOR IS FUNKY**
* Change .htaccess ms-files to ?dlb_download=$2
* .htaccess SSL redirect: 

        RewriteCond %{HTTPS} !=on
        RewriteRule .* https://%{SERVER_NAME}%{REQUEST_URI} [R,L]
* Activate openlab-grade-comments plugin on main site (to filter comments on BP activity pages)


## 1.3.3
* Add 'Alumni' account type in BP profile fields settings

## 1.3.1
* Activate Grader on main site
* Enable Twenty Thirteen

## 1.3
.htaccess rule for bp-group-documents

## 1.2.2
* Check whether Achievements is running - loader file may have changed names
* Run WP Update Network wizard
* Resave the Featured Content widget
* Implement the .htaccess botnet redirect; see openlabdev.org .htaccess

## 1.1.5
* Network activate Resize After Upload plugin (#844)

## 1.1.3

* Run BuddyPress upgrade wizard
* Activate Genesis Connect for BP plugin
* Enter GF key from https://titlev.basecamphq.com/projects/8532394-openlab-sysadmin/posts/70432776/comments

## 1.1

* Software upgrades

    * DONE - Run BP wizard
    * DONE - Run WP Update Network wizard

* Portfolio setup

    * DONE - Create Portfolio WP page
    * DONE - Associate Portfolio WP page with Portfolio Template
    * DONE - Create portfolio-template blogs

* xprofile

    * DONE - Make the Department and Major fields required

* template blogs

    * DONE - make sure the blog templates (template-course, etc) are set to fully Public

* help pages

    * DONE - See http://openlab.citytech.cuny.edu/redmine/issues/641#note-18

## 1.0.3

* Change URL of 'image-credits' pages to 'credits'