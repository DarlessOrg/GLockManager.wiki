# Description
Let's say you have your logic in a file called main.c then the Makefile would look like:
```
CC = gcc -g -Wall
GLIB_LIBS = $(shell pkg-config --libs glib-2.0)
INCLUDE = $(shell pkg-config --cflags glib-2.0)
PRG_NAME = "prg.o"

all: compile

compile:
       $(CC) g_lock_manager.c $(INCLUDE) main.c -lg_lock_manager $(GLIB_LIBS) -o ${PRG_NAME}
```