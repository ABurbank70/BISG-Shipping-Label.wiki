This code tries to create a BISG compliant Shipping label (common carrier, not UPS) to print to a Zebra thermal label printer (in ZPL, a specific language to that type of printer).

The SHIP FROM data is in the file, you can edit those lines to change the default (or just keep changing them every time you launch the program).  You'll also want to change the **$company_code** variable if you have an assigned company code from the UCC/EAN/GS1 group.

The UI is in Tk:

![Screenshot](https://github.com/ABurbank70/BISG-Shipping-Label/blob/master/Shipping_small.png)

The label generated (this didn't scan well, it looks better on paper):

![Sample Label](https://github.com/ABurbank70/BISG-Shipping-Label/blob/master/label.png)