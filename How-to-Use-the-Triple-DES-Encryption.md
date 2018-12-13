A video of the system in use can be found from the Video Demonstration page. The important steps are:
* Turn reset switch on (SW17)
* Specify encryption or decryption (SW15)
    * High is decryption, low is encryption
* Input message: 2 options
    * Keyboard
        * Type hexadecimal digits to input (0-9, a-f)
        * Backspace removes the last entered value
        * Delete clears all input
    * DE2 Switches
        * Input a number 0-15 using SW[3:0] (where SW3 is most significant bit, SW0 is least significant bit)
        * Use KEY3 to enter the value and move on to the next digit
        * Use KEY2 to remove the last entered value
        * Use KEY1 to clear all input
* Read results from FPGA screen
    * Original message is displayed on the top line
    * Encrypted / decrypted result is displayed on the bottom line, once all 16 digits are entered
* (Optional) Verify process with Java DES implementation. 
    * This file is included in the Github Repository
