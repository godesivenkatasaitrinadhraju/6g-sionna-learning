1.Source bits :- the msg should be send right so that msg is source bit it will be in binary format(0's and 1's)
2.Channel coding:- this is where we add extra bits to the source bit so that receiver can fix the errors
3.Modulation:- the msg signal is added to the high frequency carrier signal.so here group of bits converts into symbols.
4.OFDM: puts the symbols on many parallel subcarriers and adds a cyclic prefix. This makes the signal robust against multipath.
5.Wireless channel: the signal gets attenuated, delayed, reflected and mixed with noise.
6. Channel estimation: uses known pilot symbols to work out how the channel changed the signal.
7. Equalization: undoes the channel's effect using that estimate
8.Demodulation:- here we separate the msg signal from carrier signal.So we convert symbols into group of bits.
9.Channel decoding:- here we use extra bits to fix the error ang get the original data bits
