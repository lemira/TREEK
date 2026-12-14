# Installation

TreeK is installed as a Joomla package.

## Requirements

TreeK Free and Pro 3.1.1 support Kunena 7.0.11, 7.1.0, 7.1.1, and 7.1.2 on Joomla 5.4, 6.0, 6.1, and 6.2.

For Kunena 7.1.2, the minimum Joomla versions are 5.4.12, 6.0.4, 6.1.4, and 6.2.2 in the corresponding Joomla series. Kunena 7.1.x requires PHP 8.3 or later.

With Kunena 7.0.11, TreeK supports Joomla 5.4.7 or later on the 5.4 series. With Kunena 7.1.0 or 7.1.1, Joomla 5.4.10 or later is required on that series.

An internet connection is required during installation to download the matching TreeK template files. Reinstall TreeK after updating Kunena.

## Install TreeK Free

1. Download the latest TreeK Free package from GitHub Releases.
2. In Joomla Administrator, open **System -> Install -> Extensions**.
3. Upload and install the TreeK package ZIP.
4. In **Extensions: Manage**, enable the **Treek - Add-on for Kunena Forum** plugin.
5. Open **Kunena -> Templates** and activate the TreeK template.

## Access Level

TreeK is normally installed with **Public** access so guests can use the post
tree.

If you set the **Treek - Add-on for Kunena Forum** plugin access level to
**Registered**, guests cannot use TreeK. In this case TreeK buttons are hidden
from guests and remain visible only to logged-in users.

## After Installation

In Kunena's **Recent Topics** tab, the **Replies** number for topics with responses is clickable and highlighted in color. Clicking this number opens the topic's post tree.

If you have already entered a topic, you can access the post tree by clicking the tree icon located in the header of each post.

The settings window closes after 15 seconds of inactivity by default. Reopen it with **⚙ (Settings)**.

## Updating

Install the new package over the old one using Joomla extension installer. User
settings are preserved.

Normally, TreeK does not need to be uninstalled before updating. Uninstalling is
only needed when you want to remove TreeK completely, reset its extension state,
or restore Kunena files from a backup.

If Kunena is updated, install or update TreeK again after the Kunena update.
Kunena updates can replace files that TreeK patches during installation.

## Troubleshooting

If the tree does not open:

- confirm that the TreeK AJAX plugin is enabled;
- confirm that Kunena is installed and working;
- clear Joomla and browser cache;
- check whether the current Kunena template is TreeK.

### AJAX Diagnostics

If the tree still does not open, enable **Debug AJAX log** in the **Treek -
Add-on for Kunena Forum** plugin settings. Then open a Kunena topic and click
the TreeK icon once to reproduce the problem.

TreeK writes AJAX diagnostics to:

```text
administrator/logs/treek_ajax.php
```

If your Joomla log folder has been changed, use the path shown in **System ->
Global Configuration -> System -> Path to Log Folder**.

The `treek_install.php` file is only the installation/update log. It is not the
AJAX diagnostic log.

After testing, disable **Debug AJAX log** again.
