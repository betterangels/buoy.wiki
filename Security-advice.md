> [Wiki](Home) ▸ **Security advice**

This guide describes how to use Buoy in the safest and most secure way possible. While you don't have to follow most (or even any) recommendations in this guide for Buoy to work, the more of these guidelines you are able to follow the safer you will be whenever you use Buoy. Most of these guidelines can also be applied to other apps or websites, too, although this guide is specific to Better Angels' Buoy.

# Protecting access to your user account

When a service provider installs the Buoy software on their server, the software checks for the presence of additional security tools and warns the person performing the installation if those are missing. These additional security tools include plugins like [Google Authenticator](https://wordpress.org/plugins/google-authenticator/) and, when one becomes available, an [SQRL](https://www.grc.com/sqrl/sqrl.htm) plugin, that enable you to add additional protections against unauthorized access to your Buoy account so that it is more difficult for other people to impersonate you.

If these extra security tools are not available on your Buoy installation, consider prodding your service provider into adding them so that you and everyone else who uses their Buoy instance can benefit from them. We only ever recommend free software.

## Protect your Buoy account with 2-factor authentication

Two-factor authentication is a mechanism that adds an additional password to your account on top of your existing username and password combination. This second password, however, is randomly generated each time you want to log in. Buoy admins can install one of [many WordPress plugins to enable two-factor authentication with Buoy](https://codex.wordpress.org/Two_Step_Authentication#Plugins_for_Two-Step_Authentication).

TK-complete me!

# Documenting evidence of a crisis situation

We recommend using [CameraV](https://guardianproject.info/apps/camerav/) for gathering evidence of abuse, including for taking photographs of injuries sustained after a violent incident and for photographing abuses such as police brutality as they occur. CameraV is a free software project [available as an Android app](https://play.google.com/store/apps/details?id=org.witness.informacam.app).

# Advice for Buoy administrators

## Protect against eavesdropping by using a free TLS certificate from LetsEncrypt.org for HTTPS browsing

Unless you take additional precautions, everything anyone does on your site, including sending and responding to Buoy alerts, will be visible to anyone who cares to look even if they are not signed into your site. This is a clear and present danger to the privacy of your Buoy's users. To prevent this, you must secure your site's Web browsing connections.

### What is HTTPS/TLS/SSL?

Adding a TLS (sometimes called an "SSL") certificate to your website is a good way to make it more difficult for attackers to snoop on the site's transactions. What adding a TLS certificate does is change the way your website and a user's web browser communicates from HTTP (the regular, insecure hypertext transfer protocol) to HTTPS (the private, **s**ecure hypertext transfer protocol). We encourage Buoy admins to *always* enforce secure (HTTPS) connections and to automatically redirect any insecure (HTTP) connections over to the secure channel for all users, all the time.

This security technology ([TLS, which stands for "Transport Layer Security"](https://en.wikipedia.org/wiki/Transport_Layer_Security)) is the same technology used by banks and other e-commerce sites to, for example, protect credit card information, passwords, and other sensitive details from being observed during an online sale, log in operation, or other page load. Although you have to take extra steps to make sure your site and its users are protected in this way, the good news is that for most popular hosting setups, it *is completely free of charge* if you obtain your certificate from the [LetsEncrypt certificate authority](https://letsencrypt.org/).

### How to set up HTTPS connections for your Buoy site

Setting up your site for private Web browsing is *usually* a matter of pressing a few buttons on the management interface provided by your Web hosting company. The following is a non-exhaustive list of Web hosting companies where you can enable TLS with a LetsEncrypt certificate for free with a few clicks, and links to their instructions of how to do so:

* [DreamHost](http://wiki.dreamhost.com/Let's_Encrypt)

For a complete list of Web hosting companies that allow you to use a free LetsEncrypt certificate, see [LetsEncrypt's Web Hosting Supporting LE wiki page](https://github.com/letsencrypt/letsencrypt/wiki/Web-Hosting-Supporting-LE#web-hosting-providers-with-lets-encrypt-support).

Once you added a LetsEncrypt security certificate to your site, you should ensure all insecure connections a user might make to your site are redirected to secure connections. The easiest way to do this is to install the [Easy HTTPS Redirection](https://wordpress.org/plugins/https-redirection/) plugin for WordPress. You install this plugin in the same way you installed Buoy itself. Once installed, turn the plugin on from its settings page as shown in [its screenshots](https://wordpress.org/plugins/https-redirection/screenshots/).

## Protect against leaks from email notifications

TK-TODO

Use the [WP PGP Encrypted Emails](https://wordpress.org/plugins/wp-pgp-encrypted-emails/) plugin.