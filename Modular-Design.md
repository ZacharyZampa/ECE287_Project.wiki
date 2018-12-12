The project is implemented in 10 Verilog (.v) files:
ECE287_Project.v - the top-level entity, which instantiates modules for getting input (Bit_Input) and displaying to screen (LCD_Display)

LCD_Input.v - contains the LCD_Display module, which takes a clock, a screenRST (which tells the screen when to refresh), and two buses (inHexChars and outHexChars) which contain the character codes for everything the board should display

Bit_Input.v - invokes the keyboard module. This module also allows a user to input the values either through FPGA switches or a PS2 type keyboard. 

Bit_Converter.v - converts a group of 4 bits into the character code for writing the hexadecimal character on the screen

keyboard.v - takes pressed buttons on the PS2 type keyboard and converts them to language the FPGA board can read. 

PS2_Controller.v - Facilitates communication between a PS2 type keyboard and the FPGA board. 

Triple_DES.v - instantiates the DES encryption modules and ensures the correct key and message values gets transmitted to the corresponding DES module

DES_Encrypter.v - the actual DES algorithm, taking the input and key and generating an output. This module is implemented combinationally, but its output is only displayed on the screen once the user has finished inputting all 16 hexadecimal characters

Subkey_Generator.v - takes the original 64-bit key, and generates the 16, 48-bit subkeys needed for the main DES algorithm

fFunction.v - implements the Feistel function, an intermediate step used in each round of the DES encryption
