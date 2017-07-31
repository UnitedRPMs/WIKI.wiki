

## Submitting packages


Rules of submission


1) A package should not already exist in any of the Fedora repositories. You should take necessary precautions to ensure no other packager is in the process of promoting the same package. 

There are cases where UnitedRPMs maintains some official multimedia packages, for compatibility. They are small exceptions. Other cases should be analyzed by the team of maintainers; The first way, if an official package is outdated, is to open a report in RedHat Bugzilla.

2) Make sure the package you want to upload is useful. Will anyone else want to use this package? Is it extremely specialized? If more than a few people would find this package useful, it is appropriate for submission.

3) Do not use "Provides" in an ".spec" file unless the package is to be renamed, for example when 'potato' became 'mr-potato'. If the package is an alternate version of an already existing package, use "Conflicts" (and "Provides" if that package is required by others). 

4) If you uses patches/tips from other sources; carefully check all files. Carefully check the ".spec" and any patch file for avoid malicious commands. rpmlint is a great tool for check.


## Disowning/Unmaintain Packages

If a maintainer cannot or does not want to maintain a package any longer, a notice should be posted to the [Github bug report](https://github.com/UnitedRPMs/issues/issues) and [Gitter maintainers group](https://gitter.im/unitedrpms-people/Maintainers), so another mainainers can maintain it. A package can still be un maintain even if no other maintainer wants to maintain it, but the maintainers should try not to drop many packages (they should not take on more than they have time for). If a package has become obsolete or is not used any longer, it can be removed completely as well.
If a package has been removed completely, it can be uploaded once again (fresh) to git repository, where a regular user can maintain the package instead of the maintainer.