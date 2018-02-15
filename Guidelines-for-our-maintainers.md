
1) The name of the git repository, is the same of the "[.spec](https://fedoraproject.org/wiki/How_to_create_an_RPM_package)" file. 
   * Avoid putting two or more "*.spec" files.

2) If the package need more of 55 minutes for build; you need use only [unibuild tool](https://github.com/UnitedRPMs/unibuild) with Circle CI.

3) Avoid build with exaggerated verbose mode, it stops the build in TravisCI. Read about [Silent Rules](https://www.gnu.org/software/automake/manual/html_node/Automake-Silent-Rules.html). 

4) Maintain constantly [your package](https://github.com/UnitedRPMs/WIKI/wiki/Who-maintains-our-packages).

5) Precaution with packages who requires a massive rebuild (specially ffmpeg, x264, x265, faad2...)

6) Make a clean "[.spec](https://docs.fedoraproject.org/ro/Fedora_Draft_Documentation/0.1/html/RPM_Guide/ch08s02s03.html)" file, other maintainers can understand and help.

7) Check if your dependencies is availables for all (Avoid the use of other (s) third-party repositories, also COPRs); We don't need others repositories.

8) If you are going to work directly with the UnitedRPMs repository, do not leave your work unfinished. Make a fork and work there first.

9) Preferably use downloadable [source code](https://fedoraproject.org/wiki/Packaging:SourceURL?rd=Packaging/SourceURL). Never put a tarball/binary/rpms in the git repository. Our tools (unibuild) downloads automatically downloables sources.

- Generally we are using "Commit Revisions" sometimes sources from some git service applies some patches solving issues. Then if you use these model, you can make the changes fastly. You can find an example [here](https://github.com/UnitedRPMs/freshplayerplugin/blob/master/freshplayerplugin.spec).
 
- If you update with some recent commit; then the release must always be incremental.

- You can use svn sources, read "Svn sources in UnitedRPMs"

10) Use a "[.gitignore](https://git-scm.com/docs/gitignore)" file, it avoids filling our repositories with garbage. "[Here our basic template](https://raw.githubusercontent.com/UnitedRPMs/faac/master/.gitignore)" .

11) Cycle updates

- We are using a similar model to "Rolling Release". Example if you update "foo" to 4.0, then "foo" is updated with the same version in each Fedora version... but we need avoid to update with alpha versions. You can use alpha version only in extreme case where you can't solve some critical issue.

12) What packages can we distribute here?

We believe in a world without ties; but we should adhere to certain points, which are inevitable. Generally, our repositories can only contain ".spec", patches, conf... files; and never brute code. Example: You love a new video player, and you want to make a fork here in UnitedRPMs, you can not make it. Make your fork in your own account, and if you want a rpm, then do it in UnitedRPMs.

- The question is; Is it beneficial for the project?
  - Avoid DMCA violations; https://github.com/github/dmca
  - Avoid controversial packages