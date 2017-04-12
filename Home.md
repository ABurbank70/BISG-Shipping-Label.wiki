***This is currently not cross-platform***  It uses `lpstat -a` to get a list of printers on the system, which only works on Linux (and possibly OSX).  

This code tries to create a BISG compliant Shipping label (common carrier, not UPS) to print to a Zebra thermal label printer (in ZPL, a specific language to that type of printer).

The SHIP FROM data is in the file, you can edit those lines to change the default (or just keep changing them every time you launch the program).  You'll also want to change the **$company_code** variable if you have an assigned company code from the UCC/EAN/GS1 group.  It will try to find a printer named /zebra/ on your system and select it, but it may guess wrong.

The UI is in Tk:

![Screenshot](https://github.com/ABurbank70/BISG-Shipping-Label/blob/master/Shipping_small_2.png)

The label generated (this didn't scan well, it looks better on 4x6 thermal stock):

![Sample Label](https://github.com/ABurbank70/BISG-Shipping-Label/blob/master/label.png)

## Requirements

+ Tk
+ Printer 
+ DBI (and libdbd_sqlite3)
+ List::Util 'first'
+ Time::Piece
+ You'll also need a Zebra type thermal printer - or at least one that understands ZPL - installed on your system as a RAW (or generic) device.  
+ Linux or OSX operating system, my printer-chooser doesn't work on WIN32

## Database

A `shipping.db` sqlite3 database will be created in the same directory as the program.  It's used to store the SSCC incremental number.  It also will store a record of the labels printed.  At some point, I'll write a front end to that to display the data.  In the mean time: `sqlite3 shipping.db` and `.dump` are your friends.