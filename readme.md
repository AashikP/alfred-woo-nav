## Credits

* Inspired by WPCOM workflow by Chris
* Workflow icon: https://www.iconfinder.com/icons/211784/navigate_icon

## WooCommerce Navigation Workflow

### What's this?

This Alfred workflow guides users to navigate WooCommerce configuration options by pasting the path to the front most app on your Mac.

### Is it useful to me?

Only if your work includes sending instructions on accessing various WooCommerce features and configuration options :)

## Setup

1. Download `WooCommerce Navigation.alfredworkflow`
2. Install the workflow on your device
3. Search for navigation paths by `wn YOUR_QUERY`

## Usage

### `wn YOUR_QUERY`

* The default keyword for stock WooCommerce navigation paths
* After typing the query, Alfred prompts for an output style: **Plain**, **Strong** (HTML `<strong>`), or **Bold** (Markdown `**`)
* Eg: For the configuration path for `Hold Stock`, launch Alfred and type `wn hold stock`, then pick a style.
* Plain output: `WooCommerce → Settings → Products → Inventory → Hold stock (minutes) → Define - Hold Stock in minutes`

### `wnn YOUR_QUERY`

* Searches the [new WooCommerce Navigation](https://developer.woocommerce.com/2021/01/15/call-to-action-create-access-for-your-extension-in-the-new-woocommerce-navigation/) paths
* Same style picker (Plain / Strong / Bold) is shown after the query

### `wne YOUR_QUERY`

* Searches navigation paths specific to **WPCOM eCommerce** sites
* Same style picker (Plain / Strong / Bold) is shown after the query

### `wnca NAME|PATH`

* Adds a new custom navigation entry to a separate `custom.db` table
* Example: `wnca WooPayments Transactions|Payments → Transactions`
* Make sure the custom name does not collide with an existing stock name — the workflow only searches the custom database when no stock match is found
* Custom entries live in a separate table so future workflow updates don't wipe them

### `wncr NAME` or `wncr PATH`

* Removes a custom name|path entry that you've added
* **This is irreversible** — there is no backup of the custom table outside your device
* **There is no warning** prior to removal

## How to update?

* **If you don't have any custom navigation paths added:** just delete the existing workflow, and install the new one

* **If you have custom navigation paths added:**
    1. Right-click on the workflow and open the folder in Finder
    2. Copy the `custom.db` file to a different folder
    3. Delete the workflow
    4. Install the latest version of the workflow
    5. Open the workflow folder in Finder, and replace the `custom.db` file with the one you copied in step 2
    6. All your custom paths should now be retained

### Changelog

#### 1.4.0

* Consolidated style variants (`wnb`, `wns`, `wnnb`, `wnns`) into a single style picker shown after `wn` / `wnn`
* Added `wne` for WPCOM eCommerce navigation paths
* Removed the `WP Admin` prefix variants (`wpn`, `wpnb`, `wpns`) and the corresponding `wp-admin-stock.db`

#### 1.3.0

* Added support for new [WooCommerce Navigation](https://developer.woocommerce.com/2021/01/15/call-to-action-create-access-for-your-extension-in-the-new-woocommerce-navigation/).

#### 1.2

* Updated navigation paths to reflect the changes to Coupon path (Marketing > Coupon)
* Default queries don't include WP Admin now.
* CSV file names changed.
