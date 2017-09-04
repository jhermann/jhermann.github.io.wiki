## Introspect Display Hardware

```sh
$ apt install read-edid
$ get-edid 2>&1 | grep busses.found
2 potential busses found: 0 2
$ get-edid -b 0 2>/dev/null | parse-edid
Section "Monitor"
	Identifier "DELL U2412M"
	ModelName "DELL U2412M"
	VendorName "DEL"
	# Monitor Manufactured week 52 of 2012
$ get-edid -b 2 2>/dev/null | parse-edid
…
```