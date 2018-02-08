# language-email for the Atom editor

## Idea

This grammar (which is [Atom](https://atom.io/) speak, not my idea) was
written because I have a particular style when writing emails. I have been
around since the early days of email, and I still consider "ye olde netiquette"
([RFC1855](https://www.ietf.org/rfc/rfc1855.txt) et al.) best practice. I have
used different editors over the years, and for most I created my own edit mode,
highlighting, profile, or whatever the mechanism was called. For the Atom
editor, a grammar is apparently the way to go, and it also gave me the
opportunity to create my first Atom package.

## Usage

As a default, the grammar will be activated for all files with *.eml* and *.email*
name suffixes. To change the quote-level of the selected text, use the menu item
Edit -> Toggle Comments (macOS default key is `Cmd-/`). Different quote-levels will
be shown in different colours, depending on your Atom theme. Lines beginning
with two dashes and a space are treated as the start of email signatures.

This grammar comes with reasonable defaults, like 72 character line length,
"soft" tabs, etc., but you can customise things via the Atom settings.

There is also a basic cleanup-feature for email text available via menus
and `Ctrl-Alt-c` which processes either the selected text or the complete
buffer content if no text has been selected. Currently it trims spaces and
tabs, leaving signature indicators intact. Note that this optional feature
can interfere with ASCII art or indentation.

## What it looks like

The image shows quote-level highlighting. The text is based on a random message from the
Postfix mailing list, with user details removed.

![Sample email](https://www.seichter.de/img/language-email/ui-sample.png)