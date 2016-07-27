df – displays disk usage information based on file system (ie: entire drives, attached media, etc)
At the command prompt, type:

``bash
Disk Free Space
df -h
``

``bash
Disk Usage
du -sh ~
``
tree=$(ls ./);

tree="DocumentRevisions-V100
.Spotlight-V100
.Trashes
.fseventsd
.vol
Applications
Library";

tree="Network
System
Users
Volumes
bin
cores
dev
etc
home
net
opt
private
sbin
tmp
usr
var";


tree="Users opt private usr var";

tree=$(ls ./);
for dir in "$(ls ./)"; do du -rshL $dir; done;

du -a
