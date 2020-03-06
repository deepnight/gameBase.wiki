# About "GetText"

About the standard: https://en.wikipedia.org/wiki/Gettext

Under **Windows**, you can use POedit to manipulate PO/POT files. It's super lightweight, open source and free: https://poedit.net/

# The philosophy

The "classic" way to do things is to write "dev English" sentences in your code, then use this "dev English" to kind-of translate to "proper English" (which will be used in the release version of your game), or translated to "proper whatever-language" you might want. 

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
