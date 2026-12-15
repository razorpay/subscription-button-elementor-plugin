=== Razorpay Subscription Button Elementor Plugin ===
Contributors: razorpay
Tags: razorpay, payments, subscription, india, ecommerce
Tested up to: 6.7
Stable tag: 1.0.6
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

== Description ==

A very simple elementor widget block native to the wordpress that lets you add a convenient button on your wordpress page. This widget is like any other wordpress plugin and can be found immediately in the widgets section.

These are the features that you will get without any premium paywalls

1.  Payments via Razorpay Subscription Button that allows you to accept recurring via subscriptions.
2.  Allows you to collect recurring payments via subscriptions based on the suggested plans.
3.  Eliminates the time and effort spent in a full-fledged payment gateway integration.
4.  No hops - your customer pays on the same page and doesn’t get redirected to a different page
5.  No extra login required for the customer to pay
6.  Fully editable form fields
7.  Logo and brand colour of your liking
8.  Collect payments in 100 currencies
9.  4 button styles
10. FREE payment receipt that goes to your customers
11. Highest security standards in PCI-DSS Compliance
12. Supports only cards for subscription payments.


== Installation ==

1. Install the plugin from the [Wordpress Plugin Directory].
2. Navigate to Razorpay Subscription Buttons Elementor → Settings to enter configuration details of Razorpay.
3. Navigate to Razorpay Subscription Buttons Elementor and check the list of buttons available on Razorpay.
4. Navigate to Pages → All Pages/Add New to embed Subscription button to WordPress page.
5. Press the ‘Edit with Elementor’ button.
6. Scroll down to general categaory,drag and drop widgets from the left panel onto the content area, 
   as well as add new  sections and columns that make up the page structure
7. Choose Subscription Button using the drop down button.

== Dependencies ==

1. Wordpress v5.7 and later


== Changelog ==

= 1.0.6 =
* Fixed a reflected XSS vulnerability in the subscription-button admin pages by escaping output

= 1.0.5 =
* Updated SDK to 2.9.0

= 1.0.4 =
* Added security enhancements

= 1.0.3 =
* Fix fatal error: Cannot use isset() on the result of an expression
* Fixed 'constant already defined' error in sdk
* Added Subscription button plan details
* Tested upto WordPress 6.0

= 1.0.2 =
* Updated Razorpay php sdk to be compatible with PHP 8.1
* Tested upto WordPress 5.9

= 1.0.1 =
* Updated Razorpay php sdk
* Tested upto WordPress 5.9

= 1.0 =
* Initial Changes
* Tested upto WordPress 5.7.2 

== Frequently Asked Questions ==

= You would need to have the following for the plugin to work seamlessly =

1) Razorpay account 
2) Key ID and secret from your razorpay account
3) Subscription button created in the razorpay dashboard (takes less than 2 mins)


= Can I change the label of the products? =

Yes, you can have to change the same on the razorpay dashboard.

= Do I need a Razorpay account for this? =

Yes, you can sign up here.

= Where can I find a report of all the transactions? =

You download all of your transactions with the details of your customers from the Razorpay dashboard in the payment button section.


== Support ==
Visit https://razorpay.com for support requests or email contact@razorpay.com.

== License ==

The Razorpay Subscription Button Elementor plugin is released under the GPLv2 license, same as that
of WordPress. See the LICENSE file for the complete LICENSE text.
