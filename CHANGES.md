moodle-theme_boost_union_child
==============================

Changes
-------

### Rolling release

* 2026-12-21 - Cleanup: Remove Boost Union Child's own locallib.php, as Boost Union does not use a locallib.php anymore and moved all of its functions into autoloaded classes. If you need local functions in your child theme, please add them as autoloaded classes as well. Raise the dependency of Boost Union to the release which brings this change likewise (see moodle-an-hochschulen/moodle-theme_boost_union#1231).
* 2026-12-20 - Cleanup: Do not include Boost Union's locallib.php in settings.php anymore, as this file is empty since Boost Union 5.3 and Boost Union Child did not use any function from it (see moodle-an-hochschulen/moodle-theme_boost_union#1231).
* 2026-12-19 - Tests: Run the Github actions workflow every Monday on a schedule, in addition to the runs on pushes and pull requests
* 2026-12-19 - Tests: Install tool_imagepicker in Github actions, just like Boost Union does, to run the Boost Union Behat scenarios which need this companion plugin completely
* 2026-12-19 - Tests: Set THEME_DESIGNER_CACHE_LIFETIME to 0 in Github actions, just like Boost Union does, to make the flavour SCSS scenario in theme designer mode pass
* 2026-06-14 - Tests: Support Behat scenarios which reference 'Boost Union' directly as string
* 2026-06-13 - Update moodle-plugin-ci.yml to match Boost Union's state
* 2026-01-03 - Add example branch which shows how to modify a mustache template from Boost Union.
* 2025-10-15 - Make codechecker happy again
* 2025-10-15 - Tests: Switch Github actions workflows to reusable workflows by Moodle an Hochschulen e.V.
* 2025-05-25 - Raise version and dependency to Boost Union 5.0
* 2025-05-25 - Change Moodle-Plugin-CI to run on Moodle Core 5.0
* 2025-05-25 - Adopt the screenshot for the theme overview page from Boost Union.
* 2025-03-30 - Add tertiary navigation to settings page after improvemeht in Boost Union, resolves #7, raise the dependency of Boost Union 4.5 likewise.
* 2024-12-29 - Support Boost Union's feature to set brand colors (and other SCSS-based things) in flavours
* 2024-10-22 - Adopt Boost Union class name changes from Boost Union 4.5, raise the dependency to Boost Union 4.5 likewise.
* 2024-10-22 - Change Moodle-Plugin-CI to run on Moodle Core 4.5
* 2024-08-11 - Updated Moodle Plugin CI to latest upstream recommendations
* 2024-07-25 - Development: Rename master branch to main, please update your clones.
* 2024-07-23 - Change Moodle-Plugin-CI to run on Moodle Core 4.4 and Boost Union 4.4
* 2024-07-23 - Make codechecker happy again.
* 2024-04-06 - Adopt Boost Union Child settings to the settings changes in the upcoming Boost Union v4.3-r11 release and for Moodle 4.4.
* 2024-03-13 - Make sure that all Boost Union settings are added to the $THEME object even if the Boost Union config was already included in some other place, resolves #3.
* 2024-02-23 - Add example branch which shows how to modify a mustache template from Moodle core.
* 2024-02-23 - Add example branch which shows how to allow the admin to configure a SCSS variable with an admin setting.
* 2024-02-20 - Cleanup and enhance the codebase for adoption and publication by Moodle an Hochschulen e.V.
* 2024-01-10 - Add Github actions
* 2023-09-15 - Initial boilerplate by Daniel Poggenpohl
