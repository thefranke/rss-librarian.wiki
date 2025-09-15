> "Knowledge is power, store it well."

# How to use

Go to a [librarian instance](#public-instances) and add a first URL of an article you would like to read later. You will be assigned a 64 character-long *random ID* that is unique and yours. It is mathematically impossible to guess this ID, so unless you give it to someone no-one else can access your feed. *If you loose your ID you will have to create a new feed.*

On the next page you will see **two important things**:
1. Your `personal URL`: Store this URL in your bookmarks! This allows you to add more articles to your `personal RSS feed`.
2. Your `personal feed`: This is your feed that you can subscribe to with your RSS/Atom reader application. It is unique and can only be managed with the `personal URL` above.

Confirm you have bookmarked both and your feed will be created, at which point you can start adding more articles.

**IMPORTANT**: After adding your first link *you need to bookmark your `personal URL`* in your browser so you can keep adding articles to your feed! **If you loose your your `personal URL` your feed cannot be recovered.**

## Tools

### Feed Preview

The `Feed Preview` is a quick way to read your stored articles in a browser. If you are on a secondary device and have not set up a feed reader yet, it's an easy way to preview your last stored articles.

### Validate Feed

In the rare instance your reader software is not displaying articles correctly, the `Validate feed` link can check if the feed validates correctly and has no errors. Warnings can lead to varying behavior in different feed readers but should not cause any other issues. Please [open a Github issue](http://github.com/thefranke/rss-librarian/issues) for any errors you see.

### Feed Bookmarklet

The `Feed Bookmarklet` can be added to your Browser bookmarks. If you click it, the current open page will be added to your feed.

### Apple Shortcut

On iOS and macOS you can use a `Apple Shortcut` to be able to quickly share URLs with your RSS-Librarian feed. To do this, simply [install this shortcut](https://www.icloud.com/shortcuts/d047b96550114317beb45bb57466a88f).

Once installed, you can click the share button in any application and share a URL to RSS-Librarian and it will be added automatically. This saves time, as you no longer need to copy and paste the URL by hand.

**IMPORTANT**: This shortcut only works for one bookmarked RSS-Librarian `personal URL` (i.e. the page you use to manage your feed). It assumes that in your bookmarks there is a URL ending on `librarian.php?id=` and then appends the shared URL as a parameter.

# How it works

**IMPORTANT**: This description assumes you are using the [default configuration](#configuration).

RSS-Librarian has two parameters: `librarian.php?id=HASH&url=SOMEPAGE`.

- `id` is a random ID for a `personal feed`. If this parameter is not supplied, RSS-Librarian will generate a new one and add a feed file corresponding to `id` into the subfolder `feeds/`.
- `url` is a URL you submit to RSS-Librarian, whose content will be extracted and added to the feed corresponding to `id`.

For each `url` posted to RSS-Librarian, the extracted content will be added to a feed file derived from `id` - if it exists in the `feeds/` folder. If it does not exist, it will be generated and written. The feed file will store a maximum of 25 entries before removing the oldest one and adding the new one.

## Example

Suppose your `id` is set to `123`, and `url` is `https://ohshitgit.com`, or simply put you call `librarian.php?id=123&url=https://ohshitgit.com`. In this case the content of `https://ohshitgit.com` is extracted and put into `feeds/123.xml`. You can subscribe to `feeds/123.xml` to retreive the article a feed-reader of your choice.

# How to self-host

## Quick & basic setup

In the most basic use-case RSS-Librarian requires you to host a single file `librarian.php`, which you can drop onto any host that supports PHP with no other requirements. Simply save [this file](https://raw.githubusercontent.com/thefranke/rss-librarian/refs/heads/main/librarian.php) and upload it to your host via your preferred SFTP application.

**IMPORANT**: RSS-Librarian creates a directory and feed files inside it, as well as a configuration file `rsslibrarian-config.config` in the same directory the PHP file has been uploaded to. This requires that this directory is writable for the local group (default setting in most cases).

## Adding local readability extraction

RSS-Librarian uses the RSS extraction of [FiveFilters](https://www.fivefilters.org/) by default. If you can spare some extra space on your host (~822 KB), you can easily add the ability to do the extraction of content locally without having to rely on FiveFilters.

To do this, [first install `composer`](https://getcomposer.org/download/) by following the instructions until you have `composer.phar` next to `librarian.php` in the directory of RSS-Librarian and execute:

```
$ php composer.phar require fivefilters/readability.php
```

This will create a directory called `vendor` inside your checkout, which you simply upload together with `librarian.php` to your host. If the RSS-Librarian sees that the `vendor` directory exists it will switch to use the local readability functionality.

## Configuration

On first launch, RSS-Librarian will generate a file on your host called `rsslibrarian-config.json`. It's a JSON file that you can edit locally and modify the settings RSS-Librarian runs on.

| Setting | Description | Default |
| - | - | - |
| `extract_content`| If this is true, RSS-Librarian will extract and store the full content of a URL in the feed. If false, only title, author and the URL will be stored without the content, which is useful for readers that use reader-mode extraction such as [FeedFlow](https://www.feedflow.dev/), and to save space. | `true` |
| `max_items` | This is the maximum number of items stored in a feed file before replacing the last item with a new URL. | `25` |
| `use_rss_format` | If true, RSS-Librarian will store feeds using [RSS 2.0](https://en.wikipedia.org/wiki/RSS). If false feeds will use the [Atom](https://en.wikipedia.org/wiki/Atom_(web_standard)) format. | `true` |
| `dir_feeds` | This is the folder that RSS-Librarian will create and store feed files in, relative to `librarian.php`. | `feeds` |
| `instance_contact` | Supply either text or HTL to specify how to contact you - the admin of the instance - or leave blank. | [Open a Github issue](http://github.com/thefranke/rss-librarian/issues) |
| `icon` | An icon to use for readers and browsers when using your instance. Leave as is for the default logo. | [librarius-02.svg](https://raw.githubusercontent.com/Warhammer40kGroup/wh40k-icon/master/src/svgs/librarius-02.svg) |
| `logo` | The logo to be used on the frontpage of RSS-Librarian. Leave as is for the default logo. | [librarius-02.svg](https://raw.githubusercontent.com/Warhammer40kGroup/wh40k-icon/master/src/svgs/librarius-02.svg) |
| `custom_xslt` | A URI to a XSLT stylesheet file. If set, RSS-Librarian will preview feeds directly by linking to the XML files. If blank, RSS-Librarian will preview feeds through [feedreader.xyz](https://feedreader.xyz) |  |
| `custom_css` | A custom CSS stylesheet to format RSS-Librarian's look. If blank will use the standard built-in CSS. | |
| `admin_id` | Pregenerated random ID which instead of a feed will reveal a simple admin interface. | |

## Instance administration

## Protect sensitive information

When deploying an instance, it is crucial to prevent the configured feeds directory (default: `feeds/`) from directory listing to protect user IDs.

Similarly, the configuration file contains the administrator's `admin_id` which can be used to send messages to all users. 

Finally, if you want to serve feed XML files directly using your stylesheet information, ensure that your host is configured for the right mimetype.

The easies solution is to add the following lines to your `.htaccess` file:

```
RewriteEngine On

# Forward to librarian
RedirectMatch 301 ^/$ /librarian.php

# Protect configuration
<Files "rsslibrarian-config.json">
    require all denied
    require host localhost
</Files>

# Set correct mimetype for RSS feed
AddType application/rss+xml xml
```

## Notifications

On first startup, RSS-Librarian generates a random ID which will be used for the administration interface. It is stored as `admin_id` in [the configuration file](#configuration).

Suppose the `admin_id` is set to `abc`. You can open `librarian.php?id=abc` and will be presented with an alternate interface which allows you to attach a simple messsage entry to all feeds on the current instance, for instance to notify users of potential downtime, URL changes etc.

# Public instances

| Country | Adress | Contact | Comment |
| - | - | - | - |
| :gb: | [https://alternator.hstn.me/librarian.php](https://alternator.hstn.me/librarian.php) | [@thefranke](http://github.com/thefranke/rss-librarian/issues) | Test instance |

# FAQ

> Why is it called RSS-Librarian instead of Feed-Librarian? 

The **RSS** in the name RSS-Librarian was used because for most people it is easier to recognize for reading feeds. RSS-Librarian supports both Atom and RSS 2.0 as containers, and may even support JSON-Feeds in the future. Whilst the technology targets *feed readers*, the name is simply chosen for easier recognition.

> Can I host my own RSS-Librarian?

Of course, simply look up the section [How to self-host](#how-to-self-host). A basic instance is extremly simple to set up. If you plan to host a public instance, please open a [open a Github issue](http://github.com/thefranke/rss-librarian/issues) and let us know!

> Is there a main instance?

At the moment no main instance exists other than a test instance to try out RSS-Librarian. A main instance however is planned within the coming months.

> Why is RSS-Librarian only storing a finite number of articles?

RSS/Atom feeds are used to communicate new articles to [a reader software](https://gist.github.com/thefranke/63853a6f8c499dc97bc17838f6cedcc2#reader-applications) such as [NetNewsWire](https://netnewswire.com/). The reader software you use can retain articles on your local device, depending on its capabilities and configuration: Typically readers store starred articles indefinitely, and all others for 3 months. RSS-Librarian is the simplest possible solution to store articles for later-reading based on your reader, not the server it is hosted on.

If you are searching for a read-it later archive and management solution, I can highly recommend [Wallabag](https://wallabag.org/), which you can also self-host and which allows you to store extracted articles on a server with a database-backend for tagging, and of course RSS support!

> How can I subscribe to all articles of a webpage instead of individual ones?

In this case you need to ask the webpage administrator to add a RSS/Atom feed that you can subscribe to with you reader. Many webpages today sadly do not provide this obvious functionality. In such cases you perhaps want to get in touch with these three projects, which provide feeds for webpages that do not have it:
* [RSS-Bridge](https://rss-bridge.org/)
* [RSSHub](https://rsshub.app/)
* [RSSBox](https://github.com/stefansundin/rssbox)