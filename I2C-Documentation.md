|Address        |Register Name  |Register Description   |Access |Reset  |Notes    |
|---|---|---|---|---|---|
|0x20	|CP_PRODUCT_ID	|Cherry Pi board product identifier	|RO	|0x42	|
|0x21	|CP_REVISION_ID	|Cherry Pi board revision identifier	|RO	|0x00	|
|0x00	|PRODUCT_ID	|PMW3901 product identifier	|RO	|0x49	|
|0x01	|REVISION_ID	|PMW3901 revision identifier	|RO	|0x00	|
|0x23	|LEDSTATUS	|Sets LED's on/off	|RW	0x00	|"Bit 0-white LED on/off
Bit 1-Blue LED on/off
Bit 2-Green LED on/off
Bit 3-Red LED on/off"
|0x24	|READ_RELATIVE	|Reads relative positions; resets accumulators	|RO	|	|"Returns 11 bytes
Byte 0-Low byte timestamp
Byte 1-timestamp
Byte 2-timestamp
Byte 3-High byte timestamp
Byte 4-Low byte X offset
Byte 5-High byte X offset
Byte 6-Low byte Y offset
Byte 7-High byte Y offset
Byte 8-Low nibble is overflow count for X; high nibble is overflow count for Y
Byte 9-Low byte CRC
Byte 10-High byte CRC"
|0x25	|REREAD_RELATIVE	|Reads relative positions	|RO	|	|"Returns 11 bytes
Byte 0-Low byte timestamp
Byte 1-timestamp
Byte 2-timestamp
Byte 3-High byte timestamp
Byte 4-Low byte X offset
Byte 5-High byte X offset
Byte 6-Low byte Y offset
Byte 7-High byte Y offset
Byte 8-Low nibble is overflow count for X; high nibble is overflow count for Y
Byte 9-Low byte CRC
Byte 10-High byte CRC"
|0x26	|ZERO_ABSOLUTE	|Zeros the absolute accumulator	|WO	|	|Send a 0 byte
|0x27	|READ_ABSOLUTE	|Reads absolute positions	|RO	|	|"Returns 14 bytes
Byte 0-Low byte timestamp
Byte 1-timestamp
Byte 2-timestamp
Byte 3-High byte timestamp
Byte 4-Low byte X
Byte 5-X
Byte 6-X
Byte 7-High byte X
Byte 8-Low byte Y
Byte 9-Y
Byte 10-Y
Byte 11-High byte Y
Byte 12-Low byte CRC
Byte 13-High byte CRC"
|0x28	|RESET	|Resets the board	|WO	|	|Send a 0 byte
|0x42	|CHANGE_I2C_ADDRESS	|Changes the I2C address for the sensor	|RW	|0x29	|Uses lowest 7-bits of the single byte parameter