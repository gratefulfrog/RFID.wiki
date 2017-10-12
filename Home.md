# RFID Reading Stuff

# Python wrapped stuff
I wrote it and tested it as far as possible. I could not test the python access to the RFID reader.

To test this:
1. cd RFID/pythonWrappedCStuff/
1. Ensure that the RFID reader is connected on ```/dev/ttyUSB0``` if not change the port in ```lib_rfid_driver.h```
1. ```$ make clean```
1. ```$ make lib```
1. ```$ ./little_test.py```

This should produce the same functionality as the corresponding C code.

Let's just hope that it does....
