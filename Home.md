Welcome to the mRemoteNGExportTool wiki!
This simple program exports all mRemoteNG connections to txt file.
The connection info format is : 
Name : "Connection Name"  HostName : "Hostname"

Build and add as External Tools like this  :

Tools Menu --> External Tools -->Right Click --> New External Tool (Shift+F4)
External Tool Properties
 Display Name : Export Connections
 Filename     : Exe path (you can find this project build output folder)
 Arguments    : The full path of confCons.xml file.

![External Tool](https://github.com/paratoner/mRemoteNGExportTool/blob/master/WikiImages/ExternalTools.png)