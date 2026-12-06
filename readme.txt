=== {eac}SoftwareRegistry Software Registration Server ===
Plugin URI:             https://swregistry.earthasylum.com/
Author:             	[EarthAsylum Consulting](https://www.earthasylum.com)
Stable tag:             1.6.4
Last Updated:           06-Dec-2026
Requires at least:      5.9
Tested up to:           7.2
Requires EAC:           3.3
Requires PHP:           8.2
Contributors:       	EarthAsylum@github,KevinBurkholder@wordpress
Donate link:            https://github.com/sponsors/EarthAsylum
Support link:			https://github.com/EarthAsylum/eacSoftwareRegistry/issues
License:                EarthAsylum Consulting Proprietary License - {eac}PLv1
License URI:            https://swregistry.earthasylum.com/end-user-license-agreement/
Tags:                   software registration, software registry, software license, license manager, registration API
GitHub URI:             https://github.com/EarthAsylum/eacSoftwareRegistry

{eac}SoftwareRegistry - A feature-rich and easily customized software registration and licensing server for WordPress.

== Description ==

= Important Update =

**Since August 2025, a free "basic edition" is available** below and on [GitHub][GitHub Repository], optionally supported via [GitHub Sponsorship][sponsorship].

-	Supports up to 50 active registrations
-	Supports 2 extension plugins
-	Install on 1 domain/site
-	All future updates included
-	~~$15.00 / Month, $180.00 / Year~~

**Paid subscription plans are still sold** on the [product site][website] for those who want the full commercial offering.

*The [Copyright](#copyright) and [End User License Agreement][EULA] still apply.*

---

📦 [Download eacSoftwareRegistry.zip][Download]  - latest release, ready to install

---

[website]:			https://swregistry.earthasylum.com/software-registration-server/
[sponsorship]:		https://github.com/sponsors/EarthAsylum
[download]:			https://swregistry.earthasylum.com/software-updates/eacsoftwareregistry.zip
[GitHub Repository]:https://github.com/EarthAsylum/eacSoftwareRegistry
[EULA]:				https://swregistry.earthasylum.com/end-user-license-agreement/

= Summary =

**{eac}SoftwareRegistry** is a WordPress software licensing and registration server with an easy to use API for
creating, activating, deactivating, and verifying software registration keys.

Registration keys may be created and updated through the administrator pages in WordPress,
but the system is far more complete when your software package implements the {eac}SoftwareRegistry API
to manage the registration.

One of two scenarios typically occur when a client receives your software:

1.  The client purchases your software, registers your software, then installs your software.

    With {eac}SoftwareRegistry, a new registration key may be created through the purchase process
    (or manually by the administrator) and then the client may enter the registration key
    and activate the registration when installing the software.

2.  The client downloads your software, installs your software, and then registers your software.

    The client is presented with a "new registration" screen when installing the software and may request
    a new registration key through the API which will automatically generate the key and activated the registration.

Registration keys may be verified via API on a scheduled basis so that any updates made by the administrator, via
other transaction, or due to renewal or expiration, are updated in the client software.

Registration status may be:

+   Pending (awaiting approval)
+   Trial (limited time trial period)
+   Active
+   Inactive
+   Expired
+   Terminated

Registrations may include (but do not require):

+   Number of users/sites/devices.
+   License level (i.e. 'basic', 'pro').
+   Valid domain(s).
+   Valid site URL(s).
+   Software product-specific options and variations.


= {eac}SoftwareRegistry Administration =

Through the {eac}SoftwareRegistry Administration screen in WordPress, you, the administrator, can create new registration keys, set or change the registration status, set effective and expiration dates, and manage other details of the registration.

= {eac}SoftwareRegistry API =

The built-in Application Program Interface (API) is a relatively simple method for your software package to communicate with your software registration server ({eac}SoftwareRegistry), automating nearly all aspects of the software registration life-cycle.

See the [API Details](#api-details) section.

= {eac}SoftwareRegistry Extensions =

Several extension plugins are available for {eac}SoftwareRegistry making it a complete and custom solution for your software registration needs. These extension plugins are *free* to all {eac}SoftwareRegistry users. Simply choose the extensions you need for your licensing and registration server.

*   **{eac}SoftwareRegistry Distribution SDK**

The added [{eac}SoftwareRegistry Software Distribution Development Kit (SDK)](https://swregistry.earthasylum.com/software-registry-sdk/) extension makes it even easier to implement software registrations in your software package.

With the inclusion of the SDK generated for your package, you may be able to implement the APIs for {eac}SoftwareRegistry in minutes with only a small amount of code.

The SDK includes everything needed to create, activate, deactivate, revise, and refresh a registration.
It also includes the storing of the registration key, the caching of the registration data, and the scheduling of verification requests.

Both WordPress and non-WordPress projects are supported by the SDK.


*   **{eac}SoftwareRegistry Software Taxonomy**

The [{eac}SoftwareRegistry Software Taxonomy](https://swregistry.earthasylum.com/software-taxonomy/) extension
is a simple plugin extension that allows you to set and override {eac}SoftwareRegistry options for specific software products. It both defines the software product as well as the server parameters used when that product is registered via your software registration api. Additionally, you may customize client emails and notifications as well as license-level restrictions. Version 2.0+ supports [self-hosted plugins on Github](https://swregistry.earthasylum.com/software-registry-hooks/) providing plugin information and automated updates in WordPress built directly from the plugin `readme.txt` file and the Github repository.
+   [{eac}SoftwareRegistry Custom Hooks](https://swregistry.earthasylum.com/software-registry-hooks/)

*   **{eac}SoftwareRegistry Custom Hooks**

With the [{eac}SoftwareRegistry Custom Hooks](https://swregistry.earthasylum.com/software-registry-hooks/) extension,
you can add custom PHP code for the many hooks (filters and actions) available in the server software.
With these hooks you can customize the registry server options, incoming API requests, outgoing API responses, and client emails and notifications.


*   **{eac}SoftwareRegistry and WooCommerce**

With the added [{eac}SoftwareRegistry WebHooks for WooCommerce](https://swregistry.earthasylum.com/webhooks-for-woocommerce/)
extension, software registrations can be created, updated, and/or terminated via [WebHooks](https://woocommerce.com/document/webhooks/) from WooCommerce.

Simply create the needed webhooks in the WooCommerce administration (order created, order updated, order deleted, order restored) and enable the corresponding end-points in {eac}SoftwareRegistry.

When an order placed on your WooCommerce site is created, the registration will be created on your software registration server. If the customer updates or cancels their order, their registration will also be updated or cancelled.

Your WooCommerce and registration server do not need to be the same server and neither needs to be running the other software. In fact, you can have multiple WooCommerce sites all sending webhook updates to your registration server.


*   **{eac}SoftwareRegistry Subscriptions for WooCommerce**

Go one step further by adding the [{eac}SoftwareRegistry Subscriptions for WooCommerce](https://swregistry.earthasylum.com/subscriptions-for-woocommerce/)
plugin to your WooCommerce store site and subscription updates will also be passed to your registration server keeping your registrations updated by your WooCommerce subscription renewals.


== API Details ==

First, from the *Distribution* tab of the *Software Registry* Settings, you will need your *API keys* and *Endpoint URL*.

= API parameters =

API parameters are passed as an array:

    $apiParams =
    [
        'registry_key'          => 'unique ID',                     // * registration key (assigned by registry server)
        'registry_name'         => 'Firstname Lastname',            //   registrant's full name
        'registry_email'        => 'email@domain.com',              // * registrant's email address
        'registry_company'      => 'Comapny/Organization Name',     //   registrant's company name
        'registry_address'      => 'Street\n City St Zip',          //   registrant's full address (textarea)
        'registry_phone'        => 'nnnnnnnnnn',                    //   registrant's phone
        'registry_product'      => 'productId',                     // * your product name/id ((your_productid))
        'registry_title'        => 'Product Title',                 //   your product title
        'registry_description'  => 'Product Description',           //   your product description
        'registry_version'      => 'M.m.p',                         //   your product version
        'registry_license'      => 'Lx',                            //   'L1'(Lite), 'L2'(Basic), 'L3'(Standard), 'L4'(Professional), 'L5'(Enterprise), 'LD'(Developer), 'LU'(Unlimited)
        'registry_count'        => int,                             //   Number of licenses (users/seats/devices)
        'registry_variations'   => array('name'=>'value',...),      //   array of name/value pairs
        'registry_options'      => array('value',...),              //   array of registry options
        'registry_domains'      => array('domain',...),             //   array of valid/registered domains
        'registry_sites'        => array('url',...),                //   array of valid/registered sites/uris
        'registry_transid'      => '',                              //   external transaction id
        'registry_timezone'     => '',                              //   standard timezone string (client timezone)
        'registry_locale'       => '',                              //   standard locale/language code
    ];

= API Remote Request =

Example code to execute the remote request

    /**
     * remote API request - builds request array and calls api_remote_request
     *
     * @param   string  $endpoint create, activate, deactivate, revise, verify
     * @param   array   $params api parameters
     * @return  object api response (decoded)
     */
    public function registryApiRequest($endpoint,$params)
    {
        $endpoint = strtolower($endpoint);
        switch ($endpoint)
        {
            case 'create':
                $apiKey = "<Registration Creation Key>";
                $method = 'PUT';
                break;
            case 'deactivate':
                $apiKey = "<Registration Update Key>";
                $method = 'DELETE';
                break;
            case 'verify':
                $apiKey = "<Registration Read Key>";
                $method = (count($params) > 1) ? 'POST' : 'GET';
                break;
            default:
                $apiKey = $this->getApiUpdateKey();
                $method = (count($params) > 1) ? 'POST' : 'GET';
                break;
        }

        $request = [
            'method'        => $method,
        ];

        $request['headers'] = [
            'Accept'        => 'application/json',
            'Referer'       =>  sprintf('%s://%s%s', isset($_SERVER['HTTPS']) ? 'https' : 'http', $_SERVER['HTTP_HOST'], $_SERVER['REQUEST_URI']),
            'Authorization' => 'Bearer '.base64_encode($apiKey),
        ];
        if (in_array($method,['GET','HEAD','DELETE'])) {
            $request['headers']['Content-Type'] = 'text/plain';
            $remoteUrl = "<API Endpoint URL>".'/'.$endpoint .'?'. http_build_query($params);
        } else {
            $request['headers']['Content-Type'] = 'application/json';
            $request['body'] = json_encode($params);
            $remoteUrl = "<API Endpoint URL>".'/'.$endpoint;
        }

        $response =  $this->api_remote_request($endpoint,$remoteUrl,$request);

        if ($response->status->code == '200') && $endpoint != 'deactivate' && isset($response->registration))
        {
            // update the current registration cache (save the registration object and key)
            $this->setRegistrationCache($response);
            // schedule the next refresh event
            $this->scheduleRegistryRefresh($response->registrar->refreshInterval,$response->registrar->refreshSchedule,$response->registration);
        }
        return $response;
    }


    /**
     * API remote request - remote http request (wp_remote_request or curl)
     *
     * @param   string  $endpoint create, activate, deactivate, verify
     * @param   string  $remoteUrl remote Url
     * @param   array   $request api request
     * @return  object api response (decoded)
     */
    public function api_remote_request($endpoint,$remoteUrl,$request)
    {
        $result = wp_remote_request($remoteUrl,$request);
        $body   = json_decode(wp_remote_retrieve_body($result));
        if (!empty($body) && isset($body->code) && isset($body->message)) {
            $result = new \wp_error($body->code,$body->message,$body->data);
        }

        if (is_wp_error($result))
        {
            $code   = $result->get_error_data() ?: [];
            $code   = $code->status ?? $result->get_error_code();
            $msg    = $result->get_error_message();
            $error  = json_decode('{"status":{"code":"'.$code.'","message":"'.addslashes($msg).'"},'.
                                 '"error":{"code":"'.$code.'","message":"'.addslashes($msg).'"}}');
            return $error;
        }

        return $body;
    }

= Using registryApiRequest() =

Create/request a new registration...

    $response = $this->registryApiRequest('create',$apiParams);

Activate an existing registration...

    $response = $this->registryApiRequest('activate',['registry_key' => "<registration_key>"]);

Deactivate an existing registration...

    $response = $this->registryApiRequest('deactivate',['registry_key' => "<registration_key>"]);

Verify or Refresh an existing registration...

    $response = $this->registryApiRequest('verify',['registry_key' => "<registration_key>"]);
    $response = $this->registryApiRequest('refresh',$apiParams);

Revise an existing registration...

    $response = $this->registryApiRequest('revise',$apiParams);

= API Remote Response =

The API response is a standard object. status->code is an http status, 200 indicating success.

    status      ->
    (
        code                  -> 200,             // HTTP status code
        message               -> '(action) ok'    // (action) = 'create', 'activate', 'deactivate', 'verify', 'revise'
    ),
    registration ->
    (
        registry_key          -> string           // UUID,
        registry_status       -> string,          // 'pending', 'trial', 'active', 'inactive', 'expired', 'terminated', 'invalid'
        registry_effective    -> string,          // DD-MMM-YYYY effective date
        registry_expires      -> string,          // DD-MMM-YYYY expiration date
        registry_name         -> string,
        registry_email        -> string,
        registry_company      -> string,
        registry_address      -> string,
        registry_phone        -> string,
        registry_product      -> string,
        registry_title        -> string,
        registry_description  -> string,
        registry_version      -> string,
        registry_license      -> string,
        registry_count        -> int,
        registry_variations   -> array,
        registry_options      -> array,
        registry_domains      -> array,
        registry_sites        -> array,
        registry_transid      -> string,
        registry_timezone     -> string,
        registry_locale       -> string,
        registry_valid        -> bool,
    ),
    registrar ->
    (
        contact               -> object(
            name              -> string           // Registrar Name
            email             -> string           // Registrar Support Email
            phone             -> string           // Registrar Telephone
            web               -> string           // Registrar Web Address
        ),
        timezone              -> string,          // standard timezone string
        locale                -> string,          // WordPress locale
        cacheTime             -> int,             // in seconds, time to cache the registration response (Default Cache Time)
        refreshInterval       -> int,             // in seconds, time before refreshing the registration (Default Refresh Time)
        refreshSchedule       -> string,          // 'hourly', 'twicedaily', 'daily', 'twiceweekly', 'weekly',  'twicemonthly', 'monthly' - corresponding to refreshInterval
        options               -> array(           // from settings page, registrar_options (Allow API to...)
            'allow_set_key',
            'allow_set_status',
            'allow_set_effective',
            'allow_set_expiration',
            'allow_activation_update'
        ),
        licenseCodes          -> object(          // may be changed by filter on registration server
            L1                -> 'Lite'
            L2                -> 'Basic'
            L3                -> 'Standard'
            L4                -> 'Professional'
            L5                -> 'Enterprise'
            LD                -> 'Developer'
            LU                -> 'Unlimited'
        ),
        notices               -> object(
            info              -> string,          // information message text
            warning           -> string,          // warning message text
            error             -> string,          // error message text
            success           -> string,          // success message text
        ),
        message               -> string,          // html message
    ),
    registryHtml              -> string,          // html (table) of human-readable registration values
    supplemental              -> mixed,           // supplemental data/html assigned via filters (developer's discretion).

= Software Distribution Development Kit =

All of this code, and more, is included in the [{eac}SoftwareRegistry Distribution SDK](https://swregistry.earthasylum.com/software-registry-sdk/)
making it very easy to implement the API into your WordPress plugin, theme, or any PHP software package.


== Installation ==

{eac}SoftwareRegistry is a derivative plugin of and requires installation and registration of [{eac}Doojigger](https://eacDoojigger.earthasylum.com/).

= Automatic Plugin Installation =

Due to the nature of this plugin, it is NOT available from the WordPress Plugin Repository and can not be installed from the WordPress Dashboard » *Plugins* » *Add New* » *Search* feature.

= Upload via WordPress Dashboard =

Installation of this plugin can be managed from the WordPress Dashboard » *Plugins* » *Add New* page. Click the [Upload Plugin] button, then select the eacSoftwareRegistry.zip file from your computer.

See [Managing Plugins -> Upload via WordPress Admin](https://wordpress.org/support/article/managing-plugins/#upload-via-wordpress-admin)

= Manual Plugin Installation =

You can install the plugin manually by extracting the eacSoftwareRegistry.zip file and uploading the 'eacSoftwareRegistry' folder to the 'wp-content/plugins' folder on your WordPress server.

See [Managing Plugins -> Manual Plugin Installation](https://wordpress.org/support/article/managing-plugins/#manual-plugin-installation-1)

= Activation =

On activation, custom tables and default settings/options are created. Be sure to visit the 'Settings' page to ensure proper configuration.

_{eac}SoftwareRegistry should NOT be Network Activated on multi-site installations._

= Updates =

Updates are managed from the WordPress Dashboard » 'Plugins' » 'Installed Plugins' page. When a new version is available, a notice is presented under this plugin. Clicking on the 'update now' link will install the update; clicking on the 'View details' will provide more information on the update from which you can click on the 'Install Update Now' button.

When updated, any custom tables and/or option changes are applied. Be sure to visit the 'Settings' page.

= Deactivation =

On deactivation, the plugin makes no changes to the system but will not be loaded until reactivated.

= Uninstall =

When uninstalled, the plugin will delete custom tables, settings, and transient data based on the options selected in the general settings. If settings have been backed up, the backup is retained and can be restored if/when re-installed. Tables are not backed up.


== Screenshots ==

1. {eac}SoftwareRegistry General Settings
![{eac}SoftwareRegistry General Settings](https://swregistry.earthasylum.com/software-updates/eacsoftwareregistry/assets/screenshot-1.png)

2. {eac}SoftwareRegistry Tools
![{eac}SoftwareRegistry Tools](https://swregistry.earthasylum.com/software-updates/eacsoftwareregistry/assets/screenshot-2.png)

3. {eac}SoftwareRegistry Distribution
![{eac}SoftwareRegistry Distribution](https://swregistry.earthasylum.com/software-updates/eacsoftwareregistry/assets/screenshot-3.png)

4. {eac}SoftwareRegistry Hooks
![{eac}SoftwareRegistry Hooks](https://swregistry.earthasylum.com/software-updates/eacsoftwareregistry/assets/screenshot-4.png)

5. {eac}SoftwareRegistry Woocommerce
![{eac}SoftwareRegistry Woocommerce](https://swregistry.earthasylum.com/software-updates/eacsoftwareregistry/assets/screenshot-5.png)

6. {eac}SoftwareRegistry Registration
![{eac}SoftwareRegistry Registration](https://swregistry.earthasylum.com/software-updates/eacsoftwareregistry/assets/screenshot-6.png)

7. {eac}SoftwareRegistry Add New Registration
![{eac}SoftwareRegistry Add New Registration](https://swregistry.earthasylum.com/software-updates/eacsoftwareregistry/assets/screenshot-7.png)

8. {eac}SoftwareRegistry All Registration
![{eac}SoftwareRegistry All Registrations](https://swregistry.earthasylum.com/software-updates/eacsoftwareregistry/assets/screenshot-8.png)


== Other Notes ==

= Additional Information =

{eac}SoftwareRegistry is a derivative plugin of and requires installation and registration of [{eac}Doojigger](https://eacDoojigger.earthasylum.com/).

= See Also =

+   [Implementing the Software Registry SDK](https://swregistry.earthasylum.com/software-registry-sdk/)
+   [{eac}SoftwareRegistry Software Taxonomy](https://swregistry.earthasylum.com/software-taxonomy/)
+   [{eac}SoftwareRegistry GitHub Hosting](https://swregistry.earthasylum.com/github-hosting/)
+   [{eac}SoftwareRegistry Custom Hooks](https://swregistry.earthasylum.com/software-registry-hooks/)
+   [{eac}SoftwareRegistry WebHooks for WooCommerce](https://swregistry.earthasylum.com/webhooks-for-woocommerce/)
+   [{eac}SoftwareRegistry Subscriptions for WooCommerce](https://swregistry.earthasylum.com/subscriptions-for-woocommerce/)


== Upgrade Notice ==

Requires {eac}Doojigger version 3.3+

= 1.5 =

As of version 1.5, PHP 7 is no longer supported; {eac}SoftwareRegistry requires PHP 8.1+


== Copyright ==

= Copyright © 2019-2026, EarthAsylum Consulting, All rights reserved. =

__This is proprietary, copyrighted software.__

+   Title to the Software will remain the exclusive intellectual property of *EarthAsylum Consulting*.

+   You, the customer, are granted a non-exclusive, non-transferable, license to access, install, and use
this software in accordance with the license level affirmed.

+   You are not permitted to share, distribute, or make available this software to any third-party.

See: [EarthAsylum Consulting EULA](https://swregistry.earthasylum.com/end-user-license-agreement/)


== Changelog ==

= Version 1.6.4 – December 6, 2026 =

+	Compatible with WordPress 7.2.
+	Using WordPress icon library to replace dashicons.
	+	Dependent of {eac}Doojigger 3.4 IconLibrary.
+	Additional concerns generated from WordPress Plugin Checker.
+	Improving (but still very much incomplete) support for language translations.

= Version 1.6.3 – November 20, 2026 =

+	Addressed concerns generated from WordPress Plugin Checker.
+	Updated WordPress Requires at least to 5.9.
+	Updated Requires PHP to 8.2.

= Version 1.6.2 – October 28, 2026 =

+	Updated registration API for compatibility with PHP 8.4+.

= Version 1.6.1 – September 22, 2026 =

+	Implemented new `dependency.php` script for automation of dependency installation.

= Version 1.6.0 – September 16, 2026 =

+   Compatible with WordPress 7.1.
+	Updated for/requires eacDoojigger 3.3.
+	Aesthetic/Nonstructural changes...
	+	Removed 'Registration' link on plugins page.
	+	Added 'Support' link on plugins page.
	+	Added 'Sponsor' link on plugins page.
+	Enhanced licensing/advanced-mode.

= Version 1.5.2 – July 20, 2026 =

+   Compatible with WordPress 7.0.
+	Fixed potential taxonomy error.

= Version 1.5.1 – November 29, 2025 =

+	Add auto-update icon to status on registration list.

= Version 1.5.0 – August 1, 2025 =

+   Requires PHP 8.1+.
+   Use `instanceOf DateTimeInterface` instead of `is_a(DateTime)` for DateTime checks.
+   Disallow license update via api.
+   Added `registrar->timezone` to api response.
+   Added `registrar->locale` to api response.
+   Added `registrar->licenseCodes` to api response.
+   Added `registry_locale` to api request.
+   Fixed date formatting to 'd-M-Y' (as documented).
+   Tweaked response notices for renewal/update/expire.
+   Use filters (via `getRegistrarSetting()` method) to get registrar options.
+   New `isDeveloperLicense()` and `isUnlimitedLicense()` methods.
+   New `registry_autoupdate` switch (via Registration admin screen).
    +   Automatically advance expiration date by *Initial Term* rather than expire.
    +   Automatically update trial to active.
+   Updated registration SDK.
+   Updated license (for github distribution).

= Version 1.4.5 – July 15, 2025 =

+   Fix array error when validating registry domains.

= Version 1.4.4 – April 19, 2025 =

+   Register distribution extension on construct.

= Version 1.4.3 – March 31, 2025 =

+   Remove unused scheduled events on install.
+   Require {eac}Doojigger 3.1.

= Version 1.4.2 – March 31, 2025 =

+   Compatible with WordPress 6.8.
+   Extensions now use `options_settings_page` action to load admin screen options.
    +   Prevents '_load_textdomain_just_in_time' notices from WordPress.

= Version 1.4.1 – November 25, 2024 =

+   Changed default email footer.
+   Use plugin `$this->wp_kses` instead of `wp_kses_post` in email templates.

= Version 1.4.0 – November 20, 2024 =

+   Compatible with WordPress 6.7 and {eac}Doojigger 3.0.
+   Added new `supplemental` key to registration api return object (developer discretion).
    +   `api_registration_supplemental` filter.
    +   `client_api_supplemental` filter with message merge.
+   Simplified api error processing.
+   Removed extraneous debugging.
+   Add REST origin (via `getRequestOrigin()`) to `allowed_http_origins` filter for CORS authorization.

= Version 1.3.7 – July 4, 2024 =

+   Fixed client email mailto link.

= Version 1.3.6 – May 13, 2024 =

+   Added license level "LU" (unlimited).
+   Minor tweaks to fix layout on smaller screen/window.
+   Requires {eac}Doojigger 2.6+

= Version 1.3.5 – April 19, 2024 =

+   Further tweaks on notification emails/templates.
+   Suppress automatic tooltips (eacDoojigger).

= Version 1.3.4 – April 15, 2024 =

+   Use replaceable email templates for client and administrator notification emails.
+   Added 'eacSoftwareRegistry_client_email_footer' filter for email footer html.
+   Improved code isolation/footprint with admin trait and includes.
+   Minor adjustments to registration page display;

= Version 1.3.3 – April 4, 2024 =

+   Allow existing inactive or terminated registration when creating new registration.
+   Fixed non-admin (webhook) post update actions.
+   Compatible with WordPress 6.5.

= Version 1.3.2 – February 18, 2024 =

+   New 'eacSoftwareRegistry_get_registration' filter.
    +   Returns registration meta or wp_error.
+   Update for Github hosting.
+   Allow loading for non-php request uri.

= Version 1.3.1 – June 14, 2023 =

+   Now USEs eacDoojigger html_input_fields trait.
+   Updated for {eac}Doojigger 2.3, supporting backend-only traits.
+   Fixed isRegistryValue in main class.
+   Added "Registration" alias to registration extension.

= Version 1.3.0 – May 9, 2023 =

+   Fixed registration activation/deactivation issues, re: status/post_status.
+   Removed global license limitations, moved to separate software_taxonomy extension.
+   Added 'refresh' end-point, like 'revise', client & server exchange any updated info.
+   Refactored main plugin and api methods.
+   Fixed registration api error messaging.
+   Updated (filters) for eacsoftwareregistry-software-taxonomy
    +   New 'registry_api_defaults' filter for create/activate/revise.
    +   New 'registrar_+' filters for registrar options.
    +   New client message filters and macro substitution.
+   Added option export/import & tools tab.
+   Tested with WordPress 6.2 and {eac}Doojigger 2.2 (required).

= Version 1.2.0 – November 20, 2022 =

+   Updated for WordPress 6.1 and {eac}Doojigger 2.0.
+   Improved auto-updater (through {eac}Doojigger).
+   Added contextual help.
+   Updated registration code.
+   Updated {eac}SoftwareRegistry distribution kit.

= Version 1.1.0 – September 21, 2022 =

+   Added settings_refresh_intervals filter.
+   Enhanced environment check on load.
+   Improved registry value sanitization.
+   Added new 'registry_title' value for short title (i.e. plugin name)
+   Added filter to exclude 'softwareregistry' comments from WP comment query.
+   Disable title field in custom post editor.
+   Moved license limitations to new extension.
+   Changed tab 'License Limitations' to 'License Limits'.
+   Information updates to the distribution tab.
+   Client and admin email can be styled in dashboard Additional Custom CSS
    +   body class = 'eacSoftwareRegistry-email'
    +   registration table class = 'eacSoftwareRegistry-table

= Version 1.0.8 – August 26, 2022 =

+   Only add actions when is_admin() (not on front-end).
+   Updated for {eac}Doojigger 1.2
+   Standardized settings link url with $this->getSettingsLink().
+   Standardized documentation link url with $this->getDocumentationLink().

= Version 1.0.7 – August 5, 2022 =

+   Updated documentation and directory structure.
+   Support eacSoftwareRegistry Custom Hooks v2

= Version 1.0.6 – July 29, 2022 =

+   Updated filter used in custom hooks.

= Version 1.0.5 – July 15, 2022 =

+   Updated registration extension.

= Version 1.0.4 – June 15, 2022 =

+   Updated "License limitations" by license level.

= Version 1.0.3 – May 22, 2022 =

+   Updated customer email message, include Additional Custom CSS.
+   Added notices to customer email.
+   Added registry_timezone (client timezone).

= Version 1.0.2 – May 17, 2022 =

+   Added "License limitations" by license level.
+   Tweaked transaction id validation & display.
+   Fixed column sorting in "All Registrations".
+   Proper parsing/removal of 'www.' domain prefix.

= Version 1.0.1 – Apr 19, 2022 =

+   Enhanced support for webhooks and subscriptions.
+   Rewrite/condense API field validation.

= Version 1.0.0 – Mar 29, 2022 =

+   After months... Initial stable release.
