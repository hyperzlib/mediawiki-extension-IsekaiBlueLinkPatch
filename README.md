# IsekaiBlueLinkPatch

This extension modifies MediaWiki's red link rules to show blue links for registered users and non-empty categories.

## Installation

Add the following line to your `LocalSettings.php` file:

```php
wfLoadExtension( 'IsekaiBlueLinkPatch' );
```

## Configuration

```php
// Enable blue links for registered users
$wgIsekaiBlueLinkPatchOnUser = true;

// Enable blue links for non-empty categories
$wgIsekaiBlueLinkPatchOnCategory = true;
```