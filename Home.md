# Welcome to the kdewallet wiki!
The wiki provides some additional information about kdewallet.

# Related projects

# Compatibility 

# API description

# Testing kdewallet
Creating a new wallet presents a dialog / wizard to create the wallet.

Additionally unlocking an existing wallet prompts you with a modal dialog to enter the password for the wallet.

Due to this, testing kdewallet on CI is not possible. On a KDE desktop environment, testing kdewallet can be done like this:
```bash
mvn '-Dtest=org.purejava.*Test*' test
```