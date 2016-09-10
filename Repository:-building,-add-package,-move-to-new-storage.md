
* Generate the gpg key, share it and add to your SourceForge account:

```
$ gpg --gen-key
```

* Edit `~/.ssh/config`:
```
 Host *.sourceforge.net
#    User YOUR_OS_USERNAME
#    IdentityFile ~/.ssh/id_rsa
```


* Request the URPMS keys from @paulcarroty, @kuboosoft or @sergiomb2

* Import the URPMS keys in your system:

```
# gpg2 --import URPMS-GPG-PRIVKEY-Fedora-24 
# gpg2 --import URPMS-GPG-PUBLICKEY-Fedora-24 
# rpm --import URPMS-GPG-PUBLICKEY-Fedora-24
```

* Create the `~/.rpmmacros`:

```
%packager       The UnitedRPMs Project (Key for UnitedRPMs infrastructure) <unitedrpms@protonmail.com>
%vendor         UnitedRPMs
%_signature     gpg
%_gpg_name      The UnitedRPMs Project
```
* Move new packages to `/tmp`

* Run script

```
$ cd /path/to/repository
$ ./add_packages.sh
```