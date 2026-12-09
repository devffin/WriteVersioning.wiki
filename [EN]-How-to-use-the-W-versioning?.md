# How to use the W versioning?

## First version

First version is always w0001.

## WV_HEX (hexadecimal versioning)

To use it, you need to convert to WV_DEC to have a number like w0231 (w00da in WV_HEX).

To convert WV_DEC to WV_HEX : **WV_HEX = HEX4(WV_DEC - floor((WV_DEC - 16) / 17))**.

## WV_DEC (decimal versioning)

To use it, just increment the number (+1) after tests.

## CONCEPT

To use it, just increment the number (w0009 -> w0010) or HW_HEX (w0009 -> w000a) after tests.
