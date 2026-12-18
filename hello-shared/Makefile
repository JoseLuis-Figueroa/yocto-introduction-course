# Toolchain selection
CROSS_COMPILE ?= aarch64-linux-gnu-
CC := $(CROSS_COMPILE)gcc 
READELF := $(CROSS_COMPILE)readelf

# Compiler flags
CFLAGS := -Wall -Wextra -O2
PIC_CFLAGS := -fPIC

.PHONY: all clean

all: hello libmessage.so

main.o: main.c message.h 
	$(CC) $(CFLAGS) -c main.c -o main.o

message.o: message.c message.h
	$(CC) $(CFLAGS) $(PIC_CFLAGS) -c message.c -o message.o

libmessage.so: message.o
	$(CC) -shared -Wl,-soname,libmessage.so -o $@ $^
	
hello: main.o libmessage.so
	$(CC) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f hello libmessage.so main.o message.o