# v1.4.2
## 12/17/2026

1. [](#bugfix)
    * Fixed page blueprints that Grav 2.2.43 and later reject with its strict parser

# v1.4.1
## 10/23/2026

1. [](#improved)
    * Multiple bugfixes and enhancements [#26](https://github.com/getgrav/grav-theme-receptar/pull/26)
    * Recipe descriptions and ingredients can be edited in the admin [#14](https://github.com/getgrav/grav-theme-receptar/pull/14)
1. [](#bugfix)
    * Blog posts with comments no longer fail on Grav 2, which dropped the `array_reverse` filter the comment list used
    * Vimeo videos play again on Grav 2
    * The previous and next links are hidden when there is no previous or next post [#17](https://github.com/getgrav/grav-theme-receptar/pull/17)
    * Fonts load over https on secure pages [#15](https://github.com/getgrav/grav-theme-receptar/pull/15)

# v1.4.0
## 01/15/2021

1. [](#improved)
    * Fixed autoescaping in preparation for Grav 1.7
1. [](#new)
    * Set Dependency of Grav 1.5.10+ which has support for new **Deferred Block** Twig extension
    * Implement assets rendering using **Deferred Block** Twig extension 

# v1.3.0
## 01/24/2017

1. [](#bugfix)
    * Fix issue when editing the Widget page from Admin
    * Add showchildpages.enabled config option [#6](https://github.com/getgrav/grav-theme-receptar/pull/6)

# v1.2.0
## 07/14/2016

1. [](#improved)
    * Added french
    * Remove unneeded streams from Theme YAML
    * Delete unused composer.json
    * Load custom.css if present in the theme's css folder
1. [](#bugfix)
    * Fix setting the page language in the html tag
    * Fix pagination

# v1.1.0
## 01/20/2016

1. [](#new)
    * Basic Multi-Language support
2. [](#bugfix)
    * Minor bugfixes for navigation

# v1.0.0
## 01/18/2016

1. [](#new)
    * ChangeLog started...
