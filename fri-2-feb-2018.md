* Change markdown to rst / sphinx

Partition  
Ubuntu installation with real time kernal patch
Boot into new installation

FRANKA networking: 
* workshop 192.168.0.88  
* workstation should be set to static ip 192.168.0.77 (this means the WStn can connect directly to the wshop controller and communicate - confirmed by ping)

This currently does not work with network switch

Library installs:  
1. libfranka
2. franka_ros


$ git clone
will give you the whole repository.

After the clone, you can list the tags with $ git tag -l and then checkout a specific tag:

$ git checkout tags/<tag_name>

