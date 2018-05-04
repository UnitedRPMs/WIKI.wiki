# About updates

## How long does it usually take between updating a package and it being pulled into the repo?

Generally it takes 1 week; is necessary to test and merge various updates. Travis/shippable/circleci builds and installs for test, automatic ( Is the first line).


## In regards to updating a package what is the process in regards to review

Clone the git repository, and make pull request... if it doesn't violate our [principles](https://github.com/UnitedRPMs/WIKI/wiki/Principles-of-UnitedRPMs-Project)/rules then welcome... Also you can to solicit merge as co-maintainer; always respecting the [code of conduct](https://github.com/UnitedRPMs/WIKI/wiki/Code-of-conduct) and the [principles](https://github.com/UnitedRPMs/WIKI/wiki/Principles-of-UnitedRPMs-Project) of UnitedRPMs project (Your love, doing pull request is a plus point). 

## In short

Each update is not automatic - first our 'rpm' repositories need to be synchronized. The best advice, make a 

`# dnf -y update --refresh`


![](http://s33.postimg.org/3kimrnbvz/update.png)

Alternative version - if you need to get all new packages right now or have any troubles:

`# dnf -y clean all && dnf -y update `
