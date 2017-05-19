
1) The name of the git repository, is the same of the ".spec.file".

2) If the package need more of 55 minutes for build; you need use only unibuild tool with Circle CI or Codefresh.

3) Avoid build with exaggerated verbose mode, it stops the build in travisCI. Read about [Silent Rules](https://www.gnu.org/software/automake/manual/html_node/Automake-Silent-Rules.html). 

4) Maintain constantly [your package](https://github.com/UnitedRPMs/WIKI/wiki/Who-maintains-our-packages).

5) Precaution with packages who requires a massive rebuild.

6) Make a clean .spec file, other maintainers can understand and help.

7) Check if your dependencies is availables for all.

8) If you are going to work directly with the UnitedRPMs repository, do not leave your work unfinished. Make a fork and work there first.

9) Preferably use downloadable source code.

10) Use a ".gitignore" file, it avoids filling our repositories with garbage.