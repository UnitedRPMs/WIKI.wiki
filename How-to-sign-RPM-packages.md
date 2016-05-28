
* Generate the gpg key and share it:

```
$ gpg --gen-key
```

* Request the URPMS keys from @paulcarroty, @kuboosoft or @sergiomb2

* Import the URPMS keys in your system:

```
# gpg2 --import URPMS-GPG-PRIVKEY-Fedora-24 
# gpg2 --import URPMS-GPG-PUBLICKEY-Fedora-24 
# rpm --import URPMS-GPG-PUBLICKEY-Fedora-24
```

* Create the config `~/.rpmmacros`:

```
%packager       The UnitedRPMs Project (Key for UnitedRPMs infrastructure) <unitedrpms@protonmail.com>
%vendor         UnitedRPMs
%_signature     gpg
%_gpg_name      The UnitedRPMs Project
```
* Sign packages:

```
# rpm --addsign *.rpm
# rpm --resign  *.rpm
```

The last command is necessary 'cause some packages need to fix signature.