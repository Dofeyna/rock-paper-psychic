# The brain against simulated players, on this computer: make -C games/rock_paper_psychic/tests
sim: sim.c ../brain.c ../brain.h
	$(CC) -O2 -Wall -Wextra $(CFLAGS) -I.. ../brain.c sim.c -o $@
	./$@
.PHONY: sim
