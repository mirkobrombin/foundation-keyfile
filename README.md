# keyfile

Reads and writes key files, the format of desktop entries and of GSettings' keyfile backend, with
the behaviour of GLib's `GKeyFile`: the same parsing, escapes, translations, comments and error
messages, and the same text when a file is written back.

```
[Desktop Entry]
Name=Files
Name[de]=Dateien
Keywords=folder;manager;
```

- `Parse`, `FromBytes` and `Open` read a file. `Flags` chooses whether comments and blank lines
  are kept, so that writing the file back leaves them in place, and whether translations for
  languages the user does not read are kept. `New` starts an empty file.
- `Value` returns a value as written. `String`, `StringList`, `Boolean`, `Integer`, `Int64`,
  `Uint64` and `Double` read it as a type.
- `LocaleString` and `LocaleStringList` pick the translation for the languages the user reads;
  `LocaleStringFor` and `LocaleStringListFor` for a given locale. `Locale` and `LocaleFor` say
  which locale the value came from.
- `Set` writes a value as given. `SetString`, `SetStringList`, `SetLocaleString`, `SetBoolean`,
  `SetInt64` and `SetUint64` escape and format it. A new key goes after the last key of its
  group, a new group at the end of the file after a blank line.
- `RemoveKey` and `RemoveGroup` remove lines. `TopComment`, `GroupComment` and `KeyComment` read
  comments; the `Set` and `Remove` variants change them.
- `Groups`, `Keys`, `Start`, `HasGroup` and `HasKey` look at what the file holds, and `Text`
  writes it out.
- `LanguageNames` lists the languages the user reads, from `LANGUAGE`, `LC_ALL`, `LC_MESSAGES`
  and `LANG` with the aliases of `locale.alias`, as `g_get_language_names` does.
  `LocaleVariants` lists the names to try for a locale, as `g_get_locale_variants` does.

Failures carry a `Failure` kind matching the codes of `GKeyFileError` and GLib's message.

Text is UTF-8. `FromBytes` keeps a byte that is not UTF-8 as U+FFFD: reading such a value as a
string fails with GLib's error and message, and writing the file back writes U+FFFD where GLib
would write the byte.

The tests run 153 cases through the same operations on GLib 2.88 and compare every line of output.

## Use

```
dependency keyfile ^0.1.0 registry foundation
```

```foundation
import keyfile

fn appName(path String) String {
    const entry = keyfile.Open(path, keyfile.NoFlags()) else {
        return ""
    }
    match entry.LocaleString("Desktop Entry", "Name") {
        Ok(name): name
        Err(_): ""
    }
}
```

## License

MIT OR Apache-2.0.
