# About "GetText"

About the standard: https://en.wikipedia.org/wiki/Gettext

Under **Windows**, you can use POedit to manipulate PO/POT files. It's super lightweight, open source and free: https://poedit.net/

# The philosophy

The "classic" way to do things is to write "dev English" sentences in your code, then use this _Dev-English_ to kind-of translate to "proper English" (which will be used in the release version of your game), or translated to "proper whatever-language" you might want. 

Note that your Dev-English are the **keys** for the translation texts. So changing your Dev-English texts will break the keys. Fortunately, **POedit** manages that really well, and properly suggests lost translations. 

# Using Lang.hx

In your code, just use calls like: `Lang._("Some translatable sentence")`. For example:

```
function myStuff() {
  trace("This is an untranslated text");
  trace( Lang.t._("This text is meant to be translated.") );
}
```

# Extracting texts

You can run `haxe langParser.hxml` from the command line to extract all strings in `Lang.t._(...)` calls to your **POT** file. 

# Using POedit

The POT file is your Dev-English text dictionary. You should store it in the `/res/lang` folder.

In POedit, open an existing PO file or create a new one (one PO file for each translation language). Use the **Catalog -> Update from POT** to update the PO file using the latest dictionary. Translate or validate entries, and save. It will generate a MO file which is the optimized/binary version of the PO file.

**Important**: all the PO and MO files should be stored in `/res/lang` folder!

Check the `Lang.init()` method to import new languages.