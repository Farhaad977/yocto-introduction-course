CROSS_COMPILE = aarch64-linux-gnu-gcc
CFLAGS = -Wall

hello: main.o libmessage.so
	$(CROSS_COMPILE) $(CFLGAGS) $< -L. -lmessage -Wl,-rpath,'$$ORIGIN' -o $@

libmessage.so: message.o
	$(CROSS_COMPILE) $(CFLAGS) -shared $^ -o $@

message.o: message.c
	$(CROSS_COMPILE) $(CFLAGS) -fPIC -c $^ -o $@

main.o: main.c
	$(CROSS_COMPILE) $(CFLAGS) -c $^ -o $@

clean:
	rm -rf hello *.o libmessage.so
