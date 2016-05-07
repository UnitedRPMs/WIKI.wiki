### Request access here: https://gitlab.com/FedoraUnited/repository/

### You need to clone our repository via git:

```
$ git clone git@gitlab.com:FedoraUnited/repository.git
// or
$ git clone https://gitlab.com/FedoraUnited/repository.git
```

### Add your packages

```
$ cd repository
$ cp /path/to/your/*src.rpm srpm/
$ cp /path/to/your/*debuginfo*.rpm x86_64/debug/
$ cp /path/to/your/*.rpm x86_64/
```

### Rebuild indexes

```
# dnf install createrepo repoview
$ cd x86_64/ && createrepo_c . -x "*debuginfo*" && repoview . -i "*debuginfo*"
$ cd x86_64/debug/ && createrepo_c . && repoview . 
$ cd srpm/ && createrepo_c . && repoview .
```

### Push your RPM packages to repository

```
$ git add .
$ git commit -m 'Added package1 v. 2.34, package2 v7.91, ..'
$ git push
```