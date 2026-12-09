# The brain against simulated players, on this computer: make -C tests (from the repo root)
sim: sim.c ../brain.c ../brain.h
	$(CC) -O2 -Wall -Wextra $(CFLAGS) -I.. ../brain.c sim.c -o $@
	./$@
.PHONY: sim
