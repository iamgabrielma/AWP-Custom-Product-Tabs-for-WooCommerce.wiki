The development wifi ok AWP-Custom-Product-Tabs-for-WooCommerce!

WC: WooCommerce
WP: WordPress
AWP: AlmondWP

Current WIP version: `[DEV 0.0.3] Almond Custom Product Tabs`
Credentials:
http://localhost/wordpress-core/build/wp-admin
root
root

`function awp_debug($parameter)`:

`woocommerce_settings_tabs_array( $settings_tabs )`: a method provided by WC to add our custom settings tab to the tabs array in WooCommerce
[WooCommerce docs](https://docs.woothemes.com/document/adding-a-section-to-a-settings-tab/)

Example of what it does:
array(8) { ["general"]=> string(7) "General" ["products"]=> string(8) "Products" ["shipping"]=> string(8) "Shipping" ["checkout"]=> string(8) "Checkout" ["account"]=> string(8) "Accounts" ["email"]=> string(6) "Emails" ["api"]=> string(3) "API" **["awp_custom_tabs"]=> string(18) "Almond Custom Tabs" }** 

`woocommerce_admin_fields()`: a method provided by WC to display the WooCommerce settings tab content. Will show the settings passed through, 

`woocommerce_update_options()`: a method provided by WC to save the WooCommerce settings tab values.

Example of what it does:
array(3) { ["section_title"]=> array(4) { ["name"]=> string(18) "Almond Custom Tabs" ["type"]=> string(5) "title" ["desc"]=> string(0) "" ["id"]=> string(32) "wc_awp_custom_tabs_section_title" } ["title"]=> array(6) { ["name"]=> string(18) "Global Custom Tabs" ["type"]=> string(11) "awp_gma_tab" ["desc"]=> string(81) "Start typing the Custom Tab name, Used for including custom tabs on all products." ["desc_tip"]=> bool(true) ["default"]=> string(0) "" ["id"]=> string(26) "wc_awp_custom_tabs_globals" } ["section_end"]=> array(2) { ["type"]=> string(10) "sectionend" ["id"]=> string(30) "wc_awp_custom_tabs_section_end" } }

`show_awp_gma_tab_field (?)
WooCommerce > Settings > Almond Custom Tabs