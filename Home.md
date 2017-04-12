This code tries to create a BISG compliant Shipping label (common carrier, not UPS) to print to a Zebra thermal label printer (in ZPL, a specific language to that type of printer).

The SHIP FROM data is in the file, you can edit those lines to change the default (or just keep changing them every time you launch the program).  You'll also want to change the **$company_code** variable if you have an assigned company code from the UCC/EAN/GS1 group.  You need to change ***$zebra_printer*** to the name of the actual printer on your system.

The UI is in Tk:

![Screenshot](https://github.com/ABurbank70/BISG-Shipping-Label/blob/master/Shipping_small_2.png)

The label generated (this didn't scan well, it looks better on paper):

![Sample Label](https://github.com/ABurbank70/BISG-Shipping-Label/blob/master/label.png)

## Requirements

Tk, Printer, DBI (and libdbd_sqlite3).  You'll also need a Zebra type thermal printer - or at least one that understands ZPL - installed on your system as a RAW (or generic) device.  