![](https://raw.githubusercontent.com/UnitedRPMs/packages/master/unitedbuildsystem.png)

# Our Git repositories

Each repository in UnitedRPMs, is possible thanks to contributors; Do you want help us? clones anybody git repository, make your changes, make a pull request; the team will test, if it works; we will merge and sync the change.

# Our build tools

We use containers and variuos CI services, also two powerfull tools called "Travis Mock" and "Unibuild"; the "Travis mock" uses mock. "unibuild" uses a similar system to '"mock"', but with fasts results, and process automaticed intelligent.


# What are you not allowed to do?

If you are a member of team; You can't touch a repository after 48/56 hrs, of the recent commit; why? Generally we have our tools building packages with massive dependencies, ffmpeg, x265, x264, libbluray ([Important Dependency Lists](http://rpmfusion.org/ImportantDependencyLists#Important_Dependency_lists) ). 

Then, the results if you touch it in the same instant the git repository, you will broke the automatic massive rebuild; and it can cause broken packages.

