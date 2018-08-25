They say a picture is worth a thousand words. Here are some screenshots of QE in action.

***

The main window. It is designed to be simple and uncluttered.

The status bar fields at the bottom show (from left to right): status messages, current encoding, edit mode, cursor position, and whether the current editor text has been modified.

![The main window](images/qe_main.png)

***

The Find and Replace dialogs. They support plain text with optional case sensitivity, regular expressions, and forward/backward search.

![The Find dialog](images/qe_find.png) 
![The Replace dialog](images/qe_replace.png)

Note that the Replace dialog can be used for simple find operations in the same way as the Find dialog. (However, the Find dialog can be configured to close automatically after the search, whereas the Replace dialog always stays open unless Replace All is used.)

***

QE supports a number of text encodings which can be selected on the fly.

![The Encoding menu](images/qe_encoding.png)

***

QE takes advantage of Qt4's font support to offer anti-aliased text.  The downside is that GPI bitmap fonts are not supported. However, most platforms include a good selection of outline fonts, including monospaced ones.

![The Font dialog](images/qe_font.png)
