# Introduction
_Translator's note: I don't speak German, and had to rely on Google Translate for the original English text, which I have modified._


Most Atari 8-bit owners know that a 1050 disk drive equipped with a Happy enhancement offers a multitude of new possibilities. This series of articles will show how they can be used.

A Happy 1050 disk drive is basically a small computer that reads and writes data to a floppy disk. The processor (CPU) is a 6502, with 8 KByte ROM and 8 KByte RAM (6K RAM in early models). The onboard CPU is responsible for data exchange between the computer (400/800/XL/XE/etc.) and the floppy disk controller (FDC). 

  In addition to the CPU, RAM and ROM chips, a 6532 RIOT ([RAM-IO-Timer](https://en.wikipedia.org/wiki/MOS_Technology_6532)) chip is included, whose tasks are discussed later in this article.

As part of the original protection of the Happy's hardware design, the Happy  ROM does not consist of a single 8-KByte block. Instead it is subdivided into two 4-KByte blocks, both of which which occupy the address range $F000 to $FFFF.  Enabling one of the 4-kbyte blocks is done by reading from specific memory addresses:

* LDA $FFF8 - this enables the first 4-KByte block at address $F000 to $FFFF.
* LDA $FFF9 - this enables the second 4-KByte block at address $F000 to $FFFF. 

To understand a disassembly of the Happy ROM, it is useful to know that for easy switching between the two blocks, two routines are copied to RAM as soon as the Happy is powered up. 

   	JSR $9600             Jumps to addressA in the other block
	.WORD addressA 

   	JSR $960A             Calls a subprogram in the other block at addressB 
	.WORD addressB 

In the Happy ROM, if you want to jump from an address in the first block to one in the second block, the destination address in the second block must be reduced by $8000. This tells the routines in RAM which block you are coming from and which one you want to jump to. 

### An example

The subroutine for calculating the track and sector number is located in block two at address $F7DB.  If you wanted to call it from block one, you would write: 

      JSR $960A 
      .WORD $77DB 

## Happy RAM memory

The address range of the on board RAM is:

* $0000 to $01FF
* $8000 to $9FFF

Note that the RAM between $9800 and $9FFF is not always accessible (e.g. not present on a 6K Happy). 

## Accessing RAM memory from the 8-bit (400/800/etc)
The onboard RAM range between $8000 and $97FF is addressed by executing an SIO Read or Write command with the RAM address as the sector number. 

For example, to read the Happy RAM memory at $8200 - $83FF, read (single density 128 byte sectors)  sectors $8200, $8280, $8300, $8380.

## Floppy Disk Controller (FDC)
The floppy controller is made by Western Digital and has the designation WD 2793-PL 02 - [wikipedia page linking to data sheet](https://en.wikipedia.org/wiki/Western_Digital_FD1771). It can be accessed through the registers at the following addresses: 

* $400 Command Register (Write)
   		(STA $400) 

* $400 Status Register (Read)
		(LDA $400) 

* $401 Track Register 

* $402 Sector register 

* $403 Data register 

The individual command codes of the FDC:

* #$88 Read sector 
* #$A8 Write sector 
* #$C0 Read address 
* #$E0 Read track 
* #$F0 Format track 
* #$D0 Force interrupt 


## RIOT 6532
The RIOT 6532 contains a complete PIA 6520 (this chip is also used in the Atari 8-bit for reading the joystick ports). There is also a timer.

The addresses (in the Happy address space) of the RIOT are:

* $280 PORTA 	- Port A
* $281 PACTL 	- Port A control register
* $282 PORTB 	- Port B
* $283 PBCTL 	- Port B control register

The function/meaning of each bit:

### PORTA 
        Bit     Value and Meaning

	7 	1 FDC requests data 
		0 FDC requests no data 

	5 	1 FDC in single-density mode 
		0 FDC in double-density 

	4 	1 Write Precompensation on
		0 write precompensation mode off 

	3 	1 Motor off 
		0 Motor on 

Bit 0 and 1 are used to define the Drive number used (drive select switches 1-4 at the back of the 1050?). 

### PORTB 
        Bit     Value and Meaning

	7 	1 Computer is sending on COMMAND line (SIO connector pin 7)
		0 Computer is not sending on COMMAND line (SIO connector  pin 7)

	6 	Data input from the serial bus 

	Bits 2 to 5 are used for the stepper motor. 

	0 	Data output on serial bus 

### Timer
For certain commands (Format Track, Read Track and Read Address), the FDC requires an index pulse from the floppy disk interface. As this index pulse is not suplied by the hardware, a timer is used instead. This returns an index pulse to the FDC once it has counted down to zero. 

The RIOT timer registers are at: 

* $294 LADTIM - Provides current value of the timer 
* $296 FASTIM - Changes the count speed 
* $29F STATIM - Sets the initial value of the timer

## Dumping the ROM
Our first goal should be to make a listing of the floppy ROM. For this we have to write a new command for the Happy. 

## The Command Table
In the Happy 1050’s RAM, at address $97A0, there is a table containing all the command symbols known to the floppy (these are the SIO commands that are set via DCOMND at address $302 in the DCB on the Atari 8-bit). This table is $20 bytes long.

The start addresses of the associated ROM routines are contained in two additional tables, starting at address $97C0 (low byte of the command start addresses) and at address $97E0 (high order byte of the command start address). 

For a Happy with a US Doubler emulator installed, it looks like this: 

$97A0 .BYTE “PWpwRrS!"? $NOHQ” 
Then there are 17 zeros (empty bytes that can be used for specifying additional commands that can be uploaded).

$97C0 .BYTE $17, $17, $12, $12, $76, $71, $93 to ..., $82, $7A 

$97E0 .BYTE $78, $78, $78, $78, $72, $72, $F7 to ..., $F6, $F6 

So, for example, the status routine (S) in ROM block one begins at address $F793 and the Q routine begins in ROM block at two at address $F67A. _[translators note, this appears to be incorrect, as both routines are in the upper half of memory, so in the first block]._

If you want to add your own commands, you must add your command symbol(s) to the table at address $97A0 onwards, and the address of the command to the tables at $97C0 and $97E0. Space for your your code for your own commands is available in RAM from $8300 to $95FF. 

The code for your command(s) must be transferred to the RAM of the Happy, which then has to be protected from being over-written by the track buffering of the Happy operating system. 

Normally, a track is read into Happy RAM (buffered), and any sectors thereafter read from that track are transferred directly from Happy RAM to the computer. This speeds up the loading of programs by about 20%.

However, if the floppy has been programmed, this buffering would over-write the memory contents and destroy the new command. Therefore, the RAM should be protected by command H (status 0, DAUX $6060). 

## Example Programs

It should be noted that a command is called as a subroutine and must therefore be exited with an RTS instruction. You will find a program that does all these tasks in [Listing 1](../blob/master/DUMP1050/Atari%20Magazin%20Article%201/listing_1.asm) 

It assumes that the new floppy command is in the 8-bit’s RAM at $9000 - $93FF and uploads the new command to the same address space in the floppy’s RAM. The new command has the symbol “X”.

[Listing 2](../blob/master/DUMP1050/Atari%20Magazin%20Article%201/listing_2.asm) is the new command X, which reads out the floppy ROM. 

To understand it, let's first look at how the Atari communicates with its peripherals. 

As soon as the computer sends a low pulse on the COMMAND line (see assignment PORTB, bit 7), the peripheral devices know that a Command Frame follows. A Command Frame consists of 5 bytes, which have the following meaning:

            Byte           Meaning
              1            DDEVIC
              2            DCOMND
              3            DAUX
              4            DAUX + 1
              5            Checksum


DDEVIC (Device ID) is used by a peripheral device to detect whether the command is meant for that device (for example, for disk drive #1, this is $31). 

DCOMND, DAUX and DAUX+1 are exactly the bytes that are in the computer at $302, $30A and $30B. 

If Device I.D. is $31 and the checksum is correct, the floppy operating system sends a $41 (acknowledgement) to the computer, which means that the command has been understood. 

The Happy then looks up the Command received using tables at $97A0, and the tables at $97C0 and S97E0 to get the starting address of the command and calls it as a subroutine. 

DAUX and DAUX+1 ($82, $83 in the Happy address space) specify the address for the 256 bytes of ROM memory that should be read. If DAUX+1 is positive, the system switches to the second 4 Kbyte block and sets the highest bit of DAUX+1. Then 256 bytes are copied from ROM to RAM. Thereafter, the system must be switched back to the first 4-kbyte block. Now the computer is signalled that the command is completed. After that, the 256 bytes is returned. 

The program in [Listing 3](../blob/master/DUMP1050/Atari%20Magazin%20Article%201/listing_3.asm) uses the new X command to read the floppy ROM. If you have all three programs as an object file on a floppy disk, then you proceed as follows: 

1. In DOS

2. Load the program from Listing 2 (The new command)

3. Start the program from Listing 1. (Floppy is programmed)

4. Start the program from Listing 3 (floppy ROM is loaded into computer)

5. Save the memory (DOS option "K. Binary Save") from $6000 - $6FFF as DROM1

6. Save the memory (DOS option "K. Binary Save") from $7000 - $7FFF  as DROM2

These two files (DROM1 and DROM2) can then be disassembled and edited. 

Note that for each “JSR $9600” and “JSR $960A”, a 2-byte address will follow that a Disassembler will surely mistakenly interpret as a command. The introduction of symbolic jump addresses also facilitates the understanding of the floppy operating system. 

## ROM addresses
To conclude this article I would like to mention a series of important ROM routines and symbolic addresses.

### Block 1

      $F000  Send buffer to computer
      $F002  Send status (Akku) to computer
      $F040  Restart
      $F1FB  Motor off
      $F212  Start motor
      $F239  Motor on
      $F275  Head to track 0
      $F2EC  Head to track
      $F362  Controler Reset
      $F40B  Evaluate command
      $F485  Send Acknowledgement
      $F48A  Send Nack
      $F48F  Send Complete
      $F494  Send Error
      $F499  Receive 1 byte from computer
      $F5BB  Read one sector
      $F6A8  Write a sector
      $F8D4  Format a track
      $FBA3  Motor light flashing on error


### Block 2

      $F0F2  Determine density 
      $F37E  Read track 1 
      $F7DB  Calculate track and sector

## Happy RAM Addresses

### Page Zero Variables

	$80  BUSID 
	$81  DKMD 
	$82  DAUX 
	$8D  track 
	$99  Buffer In Address (lo) 
	$9A  Buffer In Address (hi)  
	$8F  Status 
	$B1  Chksum 

### Happy Data Structures
        $9600 Swi jmp (Switch and jmp)  
        $960a Swi jsr (Switch and jsr) 

        $96F7 Disktype, values are:

            * #0: Enhanced Density 
            * #1: Double Density 
            * #$80: Single Density 

        $97A0 Command Table ($20 bytes long)
        $97C0 Lo byte Command Table routine addresses ($20 bytes long)
        $97E0 Hi byte Command Table routine addresses ($20 bytes long)

In the next article, we will describe the handling of each FDC command and introduce useful new commands for your Happy. If you do not want to do the work of making your own ROM-Listing, you can also get it from me (for an advance payment of DM 10.-). The two blocks are stored in Mac / 65 format) Stefan Wachter (see original article for more information).

