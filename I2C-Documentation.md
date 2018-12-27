|Address        |Register Name  |Register Description   |Access |Reset  |Notes    |
|---|---|---|---|---|---|
|0x20	|CP_PRODUCT_ID	|Cherry Pi board product identifier	|RO	|0x42	|
|0x21	|CP_REVISION_ID	|Cherry Pi board revision identifier	|RO	|0x00	|
|0x00	|PRODUCT_ID	|PMW3901 product identifier	|RO	|0x49	|
|0x01	|REVISION_ID	|PMW3901 revision identifier	|RO	|0x00	|
|0x23	|LEDSTATUS	|Sets LED's on/off	|RW	|0x00	|Bit 0-white LED on/off<br/>Bit 1-Blue LED on/off<br/>Bit 2-Green LED on/off<br/>Bit 3-Red LED on/off
|0x24	|READ_RELATIVE	|Reads relative positions; resets accumulators	|RO	|	|Returns 11 bytes<br/>Byte 0-Low byte timestamp<br/>Byte 1-timestamp<br/>Byte 2-timestamp<br/>Byte 3-High byte timestamp<br/>Byte 4-Low byte X offset<br/>Byte 5-High byte X offset<br/>Byte 6-Low byte Y offset<br/>Byte 7-High byte Y offset<br/>Byte 8-Low nibble is overflow count for X; high nibble is overflow count for Y<br/>Byte 9-Low byte CRC<br/>Byte 10-High byte CRC
|0x25	|REREAD_RELATIVE	|Reads relative positions	|RO	|	|Returns 11 bytes<br/>Byte 0-Low byte timestamp<br/>Byte 1-timestamp<br/>Byte 2-timestamp<br/>Byte 3-High byte timestamp<br/>Byte 4-Low byte X offset<br/>Byte 5-High byte X offset<br/>Byte 6-Low byte Y offset<br/>Byte 7-High byte Y offset<br/>Byte 8-Low nibble is overflow count for X; high nibble is overflow count for Y<br/>Byte 9-Low byte CRC<br/>Byte 10-High byte CRC
|0x26	|ZERO_ABSOLUTE	|Zeros the absolute accumulator	|WO	|	|Send a 0 byte
|0x27	|READ_ABSOLUTE	|Reads absolute positions	|RO	|	|Returns 14 bytes<br/>Byte 0-Low byte timestamp<br/>Byte 1-timestamp<br/>Byte 2-timestamp<br/>Byte 3-High byte timestamp<br/>Byte 4-Low byte X<br/>Byte 5-X<br/>Byte 6-X<br/>Byte 7-High byte X<br/>Byte 8-Low byte Y<br/>Byte 9-Y<br/>Byte 10-Y<br/>Byte 11-High byte Y<br/>Byte 12-Low byte CRC<br/>Byte 13-High byte CRC
|0x28	|RESET	|Resets the board	|WO	|	|Send a 0 byte
|0x42	|CHANGE_I2C_ADDRESS	|Changes the I2C address for the sensor	|RW	|0x29	|Uses lowest 7-bits of the single byte parameter