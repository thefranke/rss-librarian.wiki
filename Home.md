Welcome to the RSS-Librarian wiki!

# How to use

Go to your librarian instance ([try here](https://alternator.hstn.me/librarian.php)) and simply add your first URL. You will be assigned a 64 character-long random ID that is unique and yours.

On the next page you will see **two important things**:
1. Your *personal URL*: Store this URL in your bookmarks! This allows you to add more articles to your *personal RSS feed*.
2. Your *personal feed*: This is your feed that you can subscribe to with your RSS/Atom reader application. It is unique and can only be managed with the *personal URL* above.

**It is important** - after adding your first link - to bookmark your *personal URL* somewhere so you can keep adding links to your feed (instead of creating a new one accidentally)!

# How to deploy

## Basic setup

You can drop `librarian.php` onto any host that supports PHP with no other requirements. You can configure RSS-Librarian with a couple of parameters at the top of the file.

* `g_extract_content`: If this is true, RSS-Librarian will extract and store the full content of a URL in the feed. If false, only title, author and the URL will be stored without the content, which is useful for readers that use reader-mode extraction such as [FeedFlow](https://www.feedflow.dev/) and to save space.
* `g_max_items`: This is the maximum number of items stored in a feed file before replacing the last item with a new URL.
* `g_use_rss_format`: If true, RSS-Librarian will store feeds using [RSS 2.0](https://en.wikipedia.org/wiki/RSS). If false feeds will use the [Atom](https://en.wikipedia.org/wiki/Atom_(web_standard)) format.
* `g_dir_feeds`: This is the folder that RSS-Librarian will create and store feed files in, relative to `librarian.php`.


## How it works

RSS-Librarian has two parameters: `librarian.php?id=HASH&url=SOMEPAGE`.

- `id` is a random ID for a personal feed. If this parameter is not supplied, RSS-Librarian will generate a new one and add a feed file corresponding to `id` into the subfolder `feeds/`.
- `url` is a URL you submit to RSS-Librarian, whose content will be extracted and added to the feed corresponding to `id`.

For each `url` posted to RSS-Librarian, the extracted content will be added to a feed file derived from `id` - if it exists in the `feeds/` folder. If it does not exist, it will be generated and written. The feed file will store a maximum of 100 entries before removing the oldest one and adding the new one. If you want articles cached for a long time, either manually increase `max_items` or configure your favorite reader to cache downloaded entries longer.

## Adding local readability extraction

RSS-Librarian uses the RSS extraction of [FiveFilters](https://www.fivefilters.org/) by default. If you can spare some extra space, you can easily add the ability to do the extraction of content locally without having to rely on FiveFilters.

To do this, [first install `composer`](https://getcomposer.org/download/) by following the instructions until you have `composer.phar` next to `librarian.php` in the directory of RSS-Librarian and execute:

`php composer.phar require fivefilters/readability.php`

This will create a directory called `vendor` inside your checkout, which you simply upload together with `librarian.php` to your host. If the RSS-Librarian sees that the `vendor` directory exists it will switch to use the local readability functionality.