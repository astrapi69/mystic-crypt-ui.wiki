# Overview

Since version 6 all the build.gradle file is splitted in several section gradle files. One of them is the 'izpack.gradle' file.

Before you create the izpack installer file you have to to set the property 'createIzPackInstaller' to true and than execute the clean and the build task process with gradle.

This will automatically the signed installation jar file in the projects build directory(mystic-crypt-ui/build/distributions). The generated signed installation jar file can now be deployed for installation to any OS.

# Trouble shooting

If no installation jar file is generated, see if the property 'createIzPackInstaller' is set to true

If the following error comes 
```shell
Execution failed for task ':jar'.
> Could not get unknown property 'release.mystic-crypt.key.alias' for root project 'mystic-crypt-ui' of type org.gradle.api.Project.
```
This error means that the property 'release.mystic-crypt.key.alias' for the keystore is not set. In the gradle.properties they are the following properties for the keystore:

```
##############################
# keystore properties keys   #
##############################
mysticCryptStoreFile=release.mystic-crypt.store.file
mysticCryptStoreType=release.mystic-crypt.store.type
mysticCryptStorePassword=release.mystic-crypt.store.password
mysticCryptKeyPassword=release.mystic-crypt.key.password
mysticCryptKeyAlias=release.mystic-crypt.key.alias
```

The follow the same pattern as described in this [article](https://asterios-raptis.medium.com/protect-sensible-data-in-your-build-gradle-file-27c908293711)

# izpack migration to izpack 5

The project is migrated to to new major version izpack 5.x. 

Versions before 6.x uses old version izpack 4.x