In general, the information for **Requires** and **Provides** is generated automatically based on RPM's analysis of your code and your spec file, respectively, exception of packages without architecture "noarch" (You can approximate what RPM computes for Requires using the ldd utility) and extreme cases combinated with **epoch** tag (not recommend). However, you can amend those two lists, if needed. In special case, you can use **Conflicts** and **Obsoletes**. 

**Provides and Obsoletes** 

All provides and obsoletes come third, and may be intermixed as they tend to be closely related.

`Requires:       gnupg`

`Requires(pre):  foo`

`Requires(postun): foo`

`Conflicts:      tripwire`

`Provides:       AIDE+gpg`

`Obsoletes:      bar`


**When you create an RPM package, you can declare four types of dependencies:**

1. If your package requires a capability provided by another, define a requirement.

`Requires:ffmpeg`

2. If other packages depend on or could eventually depend on a capability in your software, declare the capability your package provides.

`Provides:locomotion`

3. If your software (or part of your software) cannot coexist simultaneously with another package, specify a conflict.

`Conflicts:ffmpeg-mix`

4. If your package deprecates another package or an older version of other software, define what has become obsolete. If your package changes name, you should list the old name as obsolete.

`Obsoletes:libav`

Each dependency is listed separately in the RPM spec file. The syntax is Type: Capability, where Type is one of the four somewhat eponymous tags (Requires, Provides, Conflicts, or Obsoletes) and Capability is the name of an optional version number. If you have more than one Capability to list, enumerate all on the same line, delimited by a space or a comma.

For example, if your application required chicken to execute, you would specify that as follows:

`Requires: chicken`

If your application required Chicken and Cow, you can write:

`Requires: chicken, cow`

Oftentimes, an application depends on a specific version or a specific major release of a package. For example, if you write Ruby code compliant with version 1.9, you depend on that version of the interpreter. To express a version dependency, add the version number to the Capability:

`Requires: ruby >= 1.9`

You can specify version numbers for any of the four types of dependencies. The syntax is identical. For instance, if your application was incompatible with versions of the Bash shell newer than version 2.0, you would write:

`Conflicts: bash > 2.0`

**There are six comparators for version number:**

1. package < revision requires that the named package has a version number less than revision.
2. package > revision specifies a package newer than revision.
3. package >= revision asks for a package greater than or equal to revision.
4. package <= revision requires a package less than or equal to revision.
5. package = revision mandates a specific revision.
6. package asks for any revision of the named package.
