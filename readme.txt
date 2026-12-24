=== ImageKit – Image & Video Optimization, CDN and DAM ===
Contributors: imagekit
Donate link:
Tags: image optimization, video optimization, cdn, webp, avif
Requires at least: 4.7
Tested up to: 7.2
Requires PHP: 5.6
Stable tag: STABLETAG
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Faster & lighter experience for your users. Deliver optimized images and videos on all platforms instantly using ImageKit.

== Description ==

Images and videos make up a critical part of all websites and mobile applications these days. They are the centerpieces of a great product and user experience. Managing your media and delivering the perfect asset, tailored and optimized for your user's device is, therefore, more critical than it has ever been. However, this takes up a lot of development and maintenance time that could have otherwise been used in building your core product. This is where ImageKit can excel.

This plugin will **automatically update your image and video URLs** so that media is fetched from ImageKit for optimization and faster delivery instead of your web server, while also giving you access to your ImageKit Media Library (DAM) right inside WordPress.

= Get the best out of all your images and videos in less than 10 minutes =

* Your existing images and videos get all the benefits instantly.
* Automatic WebP and AVIF conversion along with smart quality optimization.
* Video optimization and delivery with global video transformations.
* Responsive images with customizable breakpoints for a tailored experience across devices.
* URL-based image transformations like resize, crop, rotate, and more.
* Access and import assets from your ImageKit Media Library directly inside WordPress.
* CDN-powered delivery of images, videos, and other assets across the globe.
* Simple dashboard to monitor usage and manage your media.

= Requirements =

You just need to [Create an account](https://imagekit.io/registration) on ImageKit to use this plugin and get optimization benefits on your WordPress website instantly.

= About ImageKit =

* [Main website](https://imagekit.io)
* [Website analyzer](https://imagekit.io/website-analyzer)
* [Features](https://imagekit.io/features)
* [WordPress integration guide](https://imagekit.io/docs/integration/wordpress)
* [Developer documentation](https://imagekit.io/docs)
* [Blog](https://imagekit.io/blog)

= Support =

* Support Email: [developer@imagekit.io](mailto:developer@imagekit.io)


== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/imagekit` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the **Plugins** screen in WordPress.
3. Open **ImageKit** from your WordPress admin sidebar to run the guided **Setup Wizard** and connect your ImageKit account.
4. Customize image, video, and responsive breakpoint settings anytime from the **ImageKit** settings dashboard.
5. Browse and import assets from your **ImageKit Media Library** directly within WordPress. Check out the [WordPress integration guide](https://imagekit.io/docs/integration/wordpress) for a full walkthrough.

== Frequently Asked Questions ==

= Do I have to register on ImageKit.io to use this plugin? =

Yes, you need to [create an account](https://imagekit.io/registration) on https://imagekit.io first to use this plugin.

= How does this plugin work? =

This plugin automatically rewrites your front-end image and video URLs to use your ImageKit URL endpoint so media is optimized and delivered via ImageKit's global CDN. Your original files on WordPress are never modified.

= Does ImageKit automatically convert images to WebP and AVIF? =

Yes, ImageKit automatically detects browser support and delivers the best next-gen format (such as AVIF or WebP) along with optimal quality compression.

= Does this plugin support video optimization? =

Yes, you can enable video delivery through ImageKit and apply global video transformations from the ImageKit settings dashboard.

= Does it support responsive images? =

Yes, the plugin includes responsive image settings with customizable breakpoints so visitors receive properly sized images for their device.

= Do I have to manually change old posts to optimize their media? =

No, this plugin automatically takes care of existing and new posts.

= Can I access my ImageKit Media Library inside WordPress? =

Yes, once connected, you can browse and import images and videos directly from your ImageKit Media Library within WordPress.

= Does this plugin support custom CNAME? =

Yes, you can configure a custom domain (CNAME) for your ImageKit account and use it as your URL endpoint in the plugin settings.

= Can I configure this plugin to use ImageKit for custom upload directories? =

Yes, you can specify custom directory locations and choose which asset categories (images, videos, or other files) are delivered via ImageKit on the settings page.

= What happens if I deactivate the plugin? =

Your site immediately reverts to serving your original WordPress media URLs since your original files are never modified.

== Screenshots ==

1. Guided Setup Wizard to connect your ImageKit account in minutes.
2. ImageKit settings dashboard with asset delivery controls and usage overview.
3. Responsive image breakpoints settings.
4. Video delivery and global transformation settings.
5. ImageKit Media Library (DAM) inside WordPress.

== Changelog ==

= 5.0.2 =
* Require media upload permission when importing assets from ImageKit.

= 5.0.1 =
* Fixed PHP named arguments compatibility issue.

= 5.0.0 =
* Complete plugin rewrite with modern architecture using PHP namespaces and OOP design.
* New setup wizard with guided onboarding and credential prefill support.
* Added tri-state connection model for improved account connection management.
* New asset delivery system with category-based URL rewriting for images, videos, and other assets.
* Added video delivery settings with global video transformations support.
* Added responsive images settings with customizable breakpoint validation.
* New system report page with copy and download functionality for easier debugging.
* Redesigned admin settings UI with panel-based layout, sidebar with usage stats, and improved navigation.
* Added block editor integration for Gutenberg.
* Added Enhanced Media Library (EML) integration.
* Added REST API endpoints for settings management and wizard flow.
* Added credentials manager for secure handling of ImageKit API keys.
* Added custom icon font for plugin UI elements.
* Added i18n support with translator comments and POT file generation.
* Requires PHP 5.6 or higher.
* Requires WordPress 4.7 or higher.
* Tested up to WordPress 6.9.4.

4.1.3
Tested on Wordpress 6.4.2

4.1.2
Bug Fixes

4.1.1
Bug Fixes and tested on Wordpress 5.7.2

4.1.0
Bug Fixes. Tested for PHP 8 and Wordpress 5.6

4.0.1
Bug Fixes and Lazy Load Update

4.0.0
Bug Fixes and Added Lazy Load support

3.0.5
Modified the Registration message on settings page

3.0.4
Updated readme

3.0.2
Bug fix

3.0.1
A bug fix for checking value of imagekit_id

3.0.0
Added and updated documentation links. Simplified the integration steps.

2.0.7
Stopped transforming image urls to use ImageKit's resizing transformations.

2.0.6
Added CNAME support

== Upgrade notice ==

Updated integration steps and documentation links.
