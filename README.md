webscreensaver
==============

A screen hack which uses WebKit and works with XScreensaver or XFCE.

**NOTE:** If you are using Wayland this is unlikely to work. Wayland does not support XScreensaver.

**GNOME Users:** There have been reports of this not working with Gnome.

Dependencies
------------

 * Python 3
 * xscreensaver or xfce4-screensaver
 * GTK3
 * WebKit2 gtk

On Debian/Ubuntu, try this command:

```
    sudo apt install python3 python3-gi gir1.2-webkit2-4.1 gir1.2-gtk-3.0
```

Install (XScreensaver)
----------------------

Copy `webscreensaver` into `/usr/libexec/xscreensaver` (or `/usr/lib/screensaver` on some systems) and then edit `~/.xscreensaver`:

```
    programs:
                  webscreensaver -url <url_to_the_page_you_want>                  \n\
```

Or use a config file (see below):

```
    programs:
                  webscreensaver -c /home/user/.config/webscreensaver.ini         \n\
```

You can persist cookies by specifying a cookie file:

```
    -cookie-file <path_to_cookie_file>
```

*NOTE:* All parameters should be all on the same line as `webscreensaver`

Install (XFCE)
--------------

 1. Copy `webscreensaver` into `/usr/lib/xscreensaver`.
 2. Copy `webscreensaver.desktop` into `/usr/share/applications/screensavers`.

Config File
-----------

Instead of passing `-url` on the command line, you can use a config file.
See `webscreensaver.ini.example` for a complete reference.

```ini
[screensaver]
url = https://example.com

# Optional: persist cookies (useful for pages that require login)
# cookie_file = /home/user/.local/share/webscreensaver/cookies.txt

# Optional: disable disk cache
# disk_cache = false

# Optional: inject CSS after page load
# inject_css = body { background: black; }

# Optional: remove elements by ID (comma-separated)
# remove_ids = header, sidebar

# Optional: remove elements by tag name (comma-separated)
# remove_tags = nav, footer

# Optional: command to run when screensaver starts
# on_start = echo "screensaver started" >> /tmp/webscreensaver.log

# Optional: command to run when screensaver exits
# on_exit = echo "screensaver stopped" >> /tmp/webscreensaver.log
```

The `inject_css`, `remove_tags`, and `remove_ids` options let you customize the
page; `on_start` and `on_exit` run shell commands at screensaver start and exit:

 * `inject_css`  - CSS string injected into the page after load
 * `remove_tags` - remove all elements matching these tag names
 * `remove_ids`  - remove elements with these IDs
 * `on_start`    - command to run when the screensaver starts
 * `on_exit`     - command to run when the screensaver exits

Multiple Screensavers
---------------------

To show different pages, create multiple config files and add a separate
`~/.xscreensaver` entry for each one pointing at a different config:

```
    programs:
                  webscreensaver -c /home/user/.config/calendar.ini               \n\
                  webscreensaver -c /home/user/.config/dashboard.ini              \n\
```

XScreensaver will cycle between them according to your screensaver settings.

Credits
-------

Forked from [lmartinking/webscreensaver](https://github.com/lmartinking/webscreensaver)
by Lucas Martin-King & Thomas Reifenberger. Licensed under GPLv2.

This fork strips the built-in demo catalog and cycling in favour of a simpler
single-URL / config-file workflow, and adds `on_start`/`on_exit` hooks and
inline page customisation options.
