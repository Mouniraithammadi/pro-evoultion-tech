# Pro Evolution Tech

A WordPress site snapshot with the Electronic Gadget Store theme. The web root is the [wordpress](wordpress/) directory, one level below the repository root.

## What the repository contains

| Path | Purpose |
| --- | --- |
| [wordpress/wp-content/themes](wordpress/wp-content/themes/) | Site theme and page templates |
| [wordpress/wp-content/plugins](wordpress/wp-content/plugins/) | Installed plugin files |
| [wordpress/wp-content/uploads](wordpress/wp-content/uploads/) | Uploaded site media |
| [wordpress/wp-config-sample.php](wordpress/wp-config-sample.php) | Starting point for a local configuration |

## Reconstructing a development site

1. Set up an isolated WordPress development environment with PHP and a local database.
2. Use a fresh configuration with local database credentials and new authentication salts. Treat any credentials in the tracked configuration as exposed and replace them before deployment.
3. Review the theme and plugins before enabling them. Use the theme directory for layout changes.
4. Import a trusted database backup if you need the original content. Update the WordPress home and site URLs to the development address.

WordPress stores pages, accounts, menus, and many plugin settings in the database. The files alone cannot reproduce the original site. If the layout loads without its images, check that the upload paths match the media records in the imported database.
