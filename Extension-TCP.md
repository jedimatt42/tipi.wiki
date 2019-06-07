# TCP Extension

Represent socket access from Raw extensions. This is registered as 0x22 in RawExtensions.py

## Usage

Send a message starting with 0x22 as the first byte. 
The second byte should be socket handle number to use
The third byte is command for handle: 0x01 open, 0x02 close, 0x03 write, 0x04 read
  
For 0x01 open / follow with string in the form of "hostname:port". Tipi will return a message of 255 if connected or 0 if failed to connect. The string will be assumed to be the message length - 1.

For 0x02 close / no parameters. Tipi will return 255

For 0x03 write / follow with bytes to write to socket. Tipi will return after bytes are written with 255 or 0 if failed to write.

For 0x04 read / follow with max size to read as int (two bytes, [msb,lsb]). Tipi will return message of read socket data no greater than max size. It may read from 0 to max size. This depends on the available bytes in the socket buffer on the Raspberry PI's TCP stack. Reading 0 bytes does not indicate that the there is no more data, just that it hasn't been buffered yet. Use higher-level protocols to determine completeness. TIPI returns a 0 **length** array if the socket is not open.

socket handle numbers are a single byte 0-255



