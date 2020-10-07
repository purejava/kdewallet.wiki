# Welcome to the kdewallet wiki!
The wiki provides some additional information about kdewallet.

# Compatibility
The KDE wallet functionality itself is provided by the kwallet back-end. This table lists, which version of kdewallet matches which version of kwallet, e.g. implements / deprecates features of kwallet.
kdewallet | kwallet | Changelog | Backwards-compatible to v5.71.0
--- | ------ | ----------- | -----------
1.1.1 | v5.74.0   | <ul><li>Improve log messages</li><li>Fix availability check for kwallet deamon</li></ul> | ✅ 
1.1.0 | v5.73.0   | <ul><li>Introduce three new methods that return all "entries" in a folder</li><li>Adopt MessageHandler improvements from secret-service 1.1.0 ([#1](https://github.com/purejava/kdewallet/issues/1))</li></ul> | ✅ 
1.0.1  | v5.71.0  | Depend on dbus-java 3.2.3, that fixes issues when dealing with multiple signals of the same name but different signatures ([#110](https://github.com/hypfvieh/dbus-java/pull/110)) | ✅ 
1.0.0  | v5.71.0  | |
# API description
For the full API description, please read the [KWallet API JavaDoc](https://github.com/purejava/kdewallet/blob/master/src/main/java/org/kde/KWallet.java).

## kdewallet 1.1.0 - `entriesList`, `mapList` and `passwordList`
This release introduces three new methods as a replacement for `readEntryList`, `readMapList` and `readPasswordList`. The latter basically allow "*" as a wildcard to get a list of all the "entries" in a folder. Therefore the new methods were added, to get rid of regular expression usage for matching a certain pattern.

# Testing kdewallet
Creating a new wallet presents a dialog / wizard to create the wallet.

Additionally unlocking an existing wallet prompts you with a modal dialog to enter the password for the wallet.

Due to this, testing kdewallet on CI is not possible. On a KDE desktop environment, testing kdewallet can be done like this:
```bash
mvn '-Dtest=org.purejava.*Test*' test
```