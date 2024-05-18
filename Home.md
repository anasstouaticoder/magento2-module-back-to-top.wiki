Welcome to the magento2-module-back-to-top wiki!

## Overview
The "Back To Top" module by Anass Touati enhances user experience by providing an easy way to navigate back to the top of the page on Magento websites. It is compatible with Luma, Hyva, and other Magento themes.

## Features
Adds a "Back to Top" button to Magento pages.
Customizable appearance and position.
Smooth scrolling effect.
## Installation
### Via Composer
Navigate to your Magento root directory.
Run: composer require anasstouaticoder/magento2-module-back-to-top
Enable the module: php bin/magento module:enable AnassTouatiCoder_BackToTop
Flush the cache: php bin/magento cache:flush
### Via Zip File
Unzip to app/code/AnassTouatiCoder
Enable the module: php bin/magento module:enable AnassTouatiCoder_BackToTop
Flush the cache: php bin/magento cache:flush
## Configuration
Login to Magento Admin.
Navigate to Stores -> Configuration -> ATOUATI TOOLS -> Back To Top.
Enable the module and customize settings (label, colors, position).
## Usage
After configuration, the "Back to Top" button will appear on the specified pages, providing users with quick navigation to the top of the page.

## License
This module is licensed under the MIT License.
