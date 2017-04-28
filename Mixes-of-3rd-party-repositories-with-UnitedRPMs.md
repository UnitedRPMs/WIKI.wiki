![](https://raw.githubusercontent.com/UnitedRPMs/packages/master/Tuxok.png)

### Short answer; we don't recommend mixes of UnitedRPMs with other thirdparty...

# Why?
We cant follow or track issues from other, because maybe our packages is working fine but the package in repository "B" not.  You can't report a issue from other third-party repository in UnitedRPMs.

# Exist a way about mixes, but At your own risk

If you are considering mix 3rd Party Repositories, then you should seriously consider how to prevent unintended 'updates' from these side archives from over-writing the packages in UnitedRPMs. 

Another approach is to use the `exclude=` and `includepkgs=` options on a per sub-archive basis, in the matching .conf file found in /etc/yum.repos.d/ See: man dnf.conf

The dnf Priorities plug-in can prevent others 3rd party repositories replace our packages, or prevent updates. 
The priorities plugin can be used to enforce ordered protection of repositories, by associating priorities to repositories. Packages from repositories with a lower priority will never be used to upgrade packages that were installed from a repository with a higher priority. The priorities are also in effect when a new package is installed 

- if a package is in more than one repository, it will be installed from the repository with the highest priority. This plugin is particularly useful for anyone who uses one or more third-party repositories, as these repositories may update system files, which can potentially compromise the stability of your Fedora installation. See: priority option in man dnf.conf

## How to use priority option?

Just open up the files in /etc/yum.repos.d/ and add `priority=whatever`.
Where whatever is an integer from 1 to 99. The default priority for repositories is 99. The repositories with the lowest numerical priority number have the highest priority. 