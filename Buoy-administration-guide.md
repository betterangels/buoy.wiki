> [Wiki](Home) ▸ [[Administrator Documentation]] ▸ **Buoy Administration Guide**

This guide will attempt to provide a useful resource for introducing Buoy to your community.

# Who this guide is for

This guide is for you if you:

* already have a website, or are willing to make your own new website,
* understand the basics of how to make at least minor changes to your website,
* want to organize people in your community so you and your friends can help one another in the real world,

This guide is *not* for you if you:

* do not already have a website, and are not able or willing to make a new one,
* are unfamiliar with how to make at least minor changes to websites,
* are not yet part of a community of people who you trust to help one another in the real world.

> :information_source: If you determine that this guide is not for you, try the [[User Documentation]] instead.

# What we mean by "community-based"

Buoy is a *community-based crisis response system.* By community-based, we mean several things:

* Separate communities can have their own, independent "Buoys," without needing to know about one another.
* Individual community members can use more than one Buoy, depending on their desires or needs.
* In order to be effective, Buoy relies on groups of people who are willing and able to self-organize their own social network to provide crisis response and survivor support services themselves, separate from (or as a supplement to) corporate, governmental, academic, or non-profit institutions.

This model is radically different from the mass social media model of apps today.

> :bulb: The only grocery store in the whole world
>
> Imagine for a moment if there was only one grocery store on the whole planet. Everyone knows where to go to get food, because there is only one possible place on the planet to get it. This makes answering the question, "Where can I get dinner?" easy because, obviously, there is only one possible answer. But the problems with this model are immediately obvious. What if I live far away from the food store? If the food store owner does not like me, will he sell me food? Not only is this clearly a bad way of providing access to food for anyone who is not near the store (which would be most people on the planet), it also inherently creates a terrifyingly dystopian reality in which a small number of people have a huge amount of power and control over a much larger number of people. This model is called a *centralized architecture* because it *centralizes* power and control into the hands of a few people. Technologists sometimes call this a "SaaS" or ["Software as a Service" architecture, and it is a way of building software tools designed to take people's freedom from them](https://www.gnu.org/philosophy/who-does-that-server-really-serve.en.html).
> 
> An alternative to this is, of course, to grow one's own food and then share extra food one grows with friends and neighbors. By growing and sharing food themselves, people far away from the grocery store no longer need to rely on other people for access to food. They can make their own choices about what to grow and, therefor, what to eat. And most importantly, they will gain the freedom to never need to buy food from someone else again. This is called a *decentralized architecture* because there is no central authority from which one must receive approval before one can act autonomously in one's own community.
> 
> That's where Buoy gets its name. Rather than put just one buoy on the vast ocean of the Internet, it makes more sense to put as many buoys as possible in as many places on the ocean as possible. To do otherwise would just be silly.

* In a centralized model, one big company controls the tool. (Think Facebook.) In order to talk to your friends, you first have to talk to the company (Facebook) and ask them to relay your message to your friend. This happens so fast and automatically that you may not know it is happening, but it is. And this architecture means that you are only able to reach your friends if the people at the company choose to allow you the privilege of doing so.
* In the decentralized model Buoy uses, rather than providing a single, large intermediary through which all information flows, you can choose from one of many intermediaries based on whatever criteria you like. You can also *become* one of these intermediaries yourself, which is by definition infeasible for most people in other models.

This guide is for the people who choose to manage a given Buoy; we call them Buoy administrators.

# Installing Buoy on your WordPress-powered website

Buoy works with specific website software called [WordPress](https://wordpress.org/). To add a Buoy to your site, your site has to be using a recent version of the WordPress software. WordPress is free software and is built along the same principles of decentralization as Buoy.

To install Buoy in your website (and become "a buoy on the Internet"), follow [these steps](http://www.wpbeginner.com/beginners-guide/step-by-step-guide-to-install-a-wordpress-plugin-for-beginners/), and type in "Buoy" for the plugin name.

# Configuring your Buoy

After Buoy is installed (see [Installing Buoy on your WordPres-powered website](#installing-buoy-on-your-wordpress-powered-website)), the first thing you will want to do is configure Buoy so its behavior complies with your organization's policies or your community's expectations.

Configuring Buoy is handled on the plugin's options page, accessible from the "Settings" menu in your WordPress Dashboard.

## Providing safety information to your community

When a user activates an alert on your Buoy, the first thing they'll see is the "Safety information" that you compose from Buoy's options screen. This setting allows you to inform people in your community about nearby services, relevant hotlines, or other resources that may be useful in a crisis. Exactly what you choose to put here will be up to you and may depend on a number of factors. For example:

* What kind of crisis situation do you expect most people who use your Buoy will be in?
* What resources for this kind of crisis exist in your region?
* What are the most immediately useful resources or suggestions you can offer to people in such a crisis?

Buoy ships with a default "Safety information" template designed for domestic, dating, and intimate partner violence survivors in the New Mexico, United States area. If the Buoy you are setting up is not intended for people in this area or facing this issue, **you should change the "Safety Information" setting immediately after installing Buoy** so that it is relevant to your community.

To change the "Safety Information" in Buoy, do this:

* Log in to your Buoy-enabled website with an administrator account.
* Click on **Settings** in the left-hand menu bar. The menu bar will expand to reveal various groups of settings you can alter to customize your website.
* Click on **Buoy** under the *Settings* sub-menu. This will take you to the Buoy Settings screen where you can customize various featuers of Buoy for your website.
* Edit the "Safety information" post so it provides relevant information for your community.
* Click **Save changes** at the bottom of the page.

You can double-check that your edits have been saved by accessing the "Safety information" under the "My Team" group in the left-hand menu bar.

### How to write useful "Safety information"

The "Safety information" post is shown to every user who activates an alert on your Buoy, so it's important that what you write here is short and immediately helpful. Here are some suggestions for making sure your safety information post is useful to people in crisis:

* Whenever you mention web addresses of organizations, make sure they are clickable links.
* You can and should also [turn phone numbers into clickable links](http://www.wpbeginner.com/wp-tutorials/how-to-add-clickable-phone-numbers-for-smartphones-in-wordpress/).

## Data retention policies

You are able to configure Buoy to keep (or discard) users' information in a variety of ways. When Buoy is deployed by a small social group who use it solely for peer support, it may make sense to shorten Buoy's default retention policies so that the information about users' last known location, alert details, and uploaded media are treated as ephemeral communication and kept around only as long as is necessary to respond to a crisis. However, a social services organization may have different obligations or objectives that require them to retain some or all data about a crisis situation for a certain length of time.

### Alert time to live

The **Alert time to live** setting tells Buoy how long to keep alert data before removing it. The default is set to `2 days`, which means that alert information (an alerter's crisis message, team members' last known locations, etc.) are automatically deleted approximately 48 hours after the alert was activated.

> :warning: Buoy's automatic task scheduler depends on the WP-Cron system, which can only guarantee that a task is executed *after* a certain time, not exactly *at* a certain time. This is why, on low-traffic sites, you may notice that a task (such as clearing old alert data) doesn't happen exactly when you set it to.

### Delete attached incident media when deleting old alerts

If this option is enabled, any media that was associated with a crisis alert will also be deleted when the [alert time to live](#alert-time-to-live) has expired.

## Chat system options

One of Buoy's core features is a shared, private chat room where responders can coordinate to prepare the most appropriate action. By default, Buoy provides its own rudimentary chat system out-of-the-box but, as a Buoy administrator, you can also choose to use an alternate chat room provider.

Currently, Buoy supports the following chat room providers in addition to its own built-in chat:

* [Jitsi Meet](https://meet.jit.si/) - This chat system provides full-featured multi-user audio and video conferencing.
* [Tlk.io](https://tlk.io/) - This chat system provides enhanced text-based chat.

Plugin developers can also replace or modify the Buoy chat system by [[creating custom Buoy chat systems]].