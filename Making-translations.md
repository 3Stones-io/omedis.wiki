When developing new features or updating static content in the application, follow the steps below to ensure all user-facing text is translatable using Gettext.

1. Use dgettext/2 in Static HTML
For any static text added to your templates or views, wrap it with the dgettext/2 function to ensure it can be translated based on the user's language preference. The syntax is as follows:

```
dgettext("Context", "Your New Text Here")
```

Make sure that every piece of new static text is wrapped in this function to ensure proper localization.

2. Extract New Translations
Once you've added new text to the code, extract the translations into the .po files for each language using the following Mix task:

```
mix gettext.extract --merge
```

This command will:

Scan your project for any new calls to gettext/1. Update the .po files located under priv/gettext/ directories, adding new entries for the texts you've marked as translatable.
Update Translations

After running the extract command, navigate to the .po files in priv/gettext for each language. The new entries will appear as empty translations like this:

# priv/gettext/<language>/LC_MESSAGES/default.po

```
msgid "Your New Text Here"
msgstr ""
```

For each new entry, provide the appropriate translation by updating the msgstr value.

Example for French:
```
msgid "Your New Text Here"
msgstr "Votre nouveau texte ici"
```