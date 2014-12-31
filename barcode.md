Outputs barcodes (currently UPC-A and EAN-13) with given code to IRC. The output is on a single line with black text on white background which has been tested to be readable from onscreen using barcode reader apps.

* `=b-upc <code>` - returns the UPC-A barcode with given 12-digit code (no checksum correctness test)
* `=b-ean <code>` - returns the EAN-13 barcode with given 13-digit code (no checksum correctness test)