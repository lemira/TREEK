# Changelog

## 3.1.1

- Use HTTP response methods for template downloads and compatibility checks on current Joomla versions.

- Add a dedicated integration for Kunena 7.1.2 based on the official release.
- Check the minimum Joomla patch version required by Kunena 7.1.2 in each supported Joomla series.
- Preserve support for Kunena 7.0.11, 7.1.0, and 7.1.1.
- Remove an obsolete compatibility warning after a successful TreeK update when the new version pair is confirmed.
- Version the subject script URL so browsers refresh it after an update.

## 3.1.0

- Reply to a specific post and edit your own plain-text posts directly in the tree.
- Use **F (Open in forum)** for formatting, links, or attachments.
- A reply copies the title of the post it replies to. Use **Edit** in the full Kunena forum view with the TreeK template to change it.
- The settings window closes after 15 seconds of inactivity by default. Reopen it with **⚙ (Settings)**.
- Supports Kunena 7.0.11, 7.1.0, and 7.1.1.

## 2.0.10

- Added one installer with automatic file selection for Kunena 7.0 and 7.1.
- Added the TreeK integration monitor and compatibility catalog.
- Improved permission checks, backups, and diagnostics.

## 2.0.8

- Hide TreeK buttons from guests when the TreeK AJAX plugin access level is set to Registered.
- Documented the TreeK plugin access level behavior.

## 2.0.7

- Fixed TreeK AJAX URL generation when Joomla is installed in a subdirectory.
- Changed the TreeK installation log to English.
- Added AJAX diagnostics instructions to the installation documentation.

## 2.0.6

- Added compatibility updates for Kunena 7.0.8.
- Clarified that TreeK should be installed again after updating Kunena.

## 2.0.2

- Redesigned Heavy grid as CSS tree lines with continuous vertical branches.
- Heavy grid branch hover now highlights related vertical and horizontal line segments together.
- Added a frame option under Post excerpt - text.
- Text post excerpts can now be shown either without a frame or with a compact framed bubble.
- Heavy grid now keeps visual branches for posts whose original parent is no longer visible in the current topic after moderation.

## 2.0.1

- Preserved line breaks in text post excerpts.
- Removed extra blank lines between real text excerpt lines.
- Clarified that TreeK can normally be updated by installing the new package over the existing one.

## 2.0

- Split TreeK into Free and Pro editions.
- Added Free and Pro package builds.
- Added Pro preview items in the Free settings window.
- Added forum-view settings.
- Added settings save/restore for Pro.
- Improved reply form behavior with Comfort form header and subject suffixes.
- Added package metadata for the 2.0 release line.

## Earlier Prototype

The initial repository history contained an early prototype. The public
repository was reset to documentation and release information before the first
public TreeK Free release.
