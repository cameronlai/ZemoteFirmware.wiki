Welcome to the ZemoteFirmware wiki!

### Command Table
* TX - Transmit the button sequence, where X is the index of the button
* GX - Get button sequence, where X is the index of the button
* L - Get all command lengths, the lengths are printed in sequence
* PX - Program button sequence, where X is the index of the button
* F - Finish programming
* S - Save all sequences to EEPROM
* R - Reset all button sequences to EEPROM settings
* V - Get firmware version

### Reply format
All commands are replied with their data and then either one of the following messages
* ok, command execute successfuly
* error, the command sent from host has formatting issues or an error happened at firmware level