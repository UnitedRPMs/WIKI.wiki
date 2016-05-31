# About updates

Each update is not automatic - first our 'rpm' repositories need to be synchronized. The best advice, make a 

`# dnf -y update --refresh`


![](http://s33.postimg.org/3kimrnbvz/update.png)


Alternative version - if you need to get all new packages right now or have any troubles:

`# dnf -y clean all; dnf -y update `
