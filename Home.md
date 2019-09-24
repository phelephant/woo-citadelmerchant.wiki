# Setup

If you're being lazy, *and don't yet have WooCommerce installed*, you can use
our [CITADEL Merchant WooCommerce Bundle][bundle].

[bundle]: https://github.com/phelephant/woo-citadel-bundle

## Download and install WordPress, WooCommerce and StoreFront

Install WordPress, WooCommerce and StoreFront themes as you would normally do.

## Sign up for CITADEL Merchant account

https://citadel.li/merchant

### Create new APP

In the CITADEL Merchant Dashboard create a new App.
You will receive **public** and **secret** API keys. Write those down.

### Verify your website URL

In the CITADEL Merchant Dashboard, add, and verify your website URL.

CITADEL Merchant will issue you a token, e.g. `CLbHa7EaUJmCwS59wBLtqW2dfi0SQVdL`,
used for verifying your URL. You may use any WordPress variable (like Site Title),
but this token must appear on the root page of your URL.

One way is to temporarily edit the StoreFront theme, by finding and adjusting
the "Theme Header" `header.php` file.

![Theme Editor](https://ps.w.org/woo-citadelmerchant/assets/screenshot-4.png)

*Be careful to place your token into HTML part of the template, not the PHP part!*

You may/should delete this token after verification is over.

### Install CITADEL Merchant Payment Gateway

Search for "WooCommerce CITADEL Merchant Gateway" it in the WordPress plugin repository and click `Install`. If you want to download/install manually, use [this](https://wordpress.org/plugins/woo-citadelmerchant/) link.

### Setup CITADEL Gateway

![WooCommerce Settings](https://ps.w.org/woo-citadelmerchant/assets/screenshot-1.png)

In your WordPress admin panel, go to `WooCommerce -> Settings -> Payments`, find "CITADEL Merchant" and click `Manage`.

![CITADEL Settings](https://ps.w.org/woo-citadelmerchant/assets/screenshot-2.png)

Enter your **secret** and **public** API Keys into the relevant fields and click `Save changes`.

### Done!

That's it! Your WooCommerce store should now be ready to accept payments via CITADEL Gateway.

## If something goes wrong.

You can see the errors in the WooCommerce error log.

![Errog Log](https://ps.w.org/woo-citadelmerchant/assets/screenshot-3.png)