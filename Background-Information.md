Background Information:
The DES algorithm, as explained <a href="http://page.math.tu-berlin.de/~kant/teaching/hess/krypto-ws2006/des.htm">here</a>, takes a 64 bit message and converts it into a string of 64 encrypted bits, using a 64-bit key (of which only 56 are actually used). In order for decryption to be possible, all the operations must not lose information - so the algorithm uses only permutations (swapping the locations of bits) and XOR operations, rather than gates like AND or OR which do not allow an input to be deduced given the output and the other input. Triple DES, which we have implemented, actually performs 3 steps:

1. A DES encryption with a key A <br />
2. A DES decryption of the output of step 1, using a different key B <br />
3. A DES encryption of the output of step 2, again using key A <br />

While DES is now no longer considered secure (it is too easy to crack), triple DES is much more secure, and it is unlikely to be cracked in the near future.

The difference between encryption and decryption in DES is very slight, in terms of programming. The algorithm transforms the original 64-bit key into 16, 48-bit “subkeys” for use in the 16 main iterations - decrypting a message is achieved simply by reversing the order these subkeys are used.
