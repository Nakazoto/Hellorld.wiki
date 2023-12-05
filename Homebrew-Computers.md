# Hellorld! on Homebrew Computers with Known CPUs
There's nothing I love more than seeing the ingenuity and heart poured into homebrew computers - except for seeing "Hellorld!" running on said homebrews! If you have a computer that you built from scratch, this is 100% the place for it. Entries are in alphabetical order.

Quick links:
| | | | |
| ------------------ | ------------------ | ------------------ | ------------------ |
| [Barnacle's ROM-less 6502](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#barnacles-rom-less-6502) | [Catelyn's 6502 Testbed](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#catelyns-6502-testbed) | [CommodoreZ's Cactus](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#commodorezs-cactus) | [Frank's RC2014 Pro](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#franks-rc2014-pro) |
| [Grant Searle's Z80](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#grant-searles-minimal-chip-count-z80) | [Interis 64](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#interis-64) | [Jayne's 6502 Homebrew](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#jaynes-6502-homebrew) | [John Winan's Z80](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#john-winans-z80-retro) |
| [Kaos116's 6502](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#kaos116s-6502-homebrew) | [Kulicheg's Omen Alpha](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#kulichegs-omen-alpha) | [MAGI-B 2015](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#magi-b-2015) | [Makarcz's 6502 Kit](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#makarczs-6502-kit-mos-6502-based-sbc-from-ebay-kswichit) |
| [Makarcz's MKHBC-8-R2](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#mkhbc-8-r2-mos-6502-based-system) | [Makarcz's PAL-1](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#makarczs-modern-kim-1-replica) | [Maniek86's 6502](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#maniek86s-6502) | [MC14500_6502](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#mc14500_6502) |
| [Mspeculatrix's Zolatron64](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#mspeculatrixs-zolatron64) | [Pngwen's 1802](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#pngwens-1802-membership-card) | [PixelBrush's PIX80](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#pixelbrushs-pix80) | [Test_Nuke's Z80 Breadboard](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#test_nukes-z80-breadboard-computer) |
| [Tholin's 2650](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#tholins-2650) | [ZephyrZ80's BBZ80](https://github.com/Nakazoto/Hellorld/wiki/Homebrew-Computers#zephyrz80s-bbz80) | | |

## Barnacle's ROM-less 6502
I'm (barnacle) looking at ways in which a single board computer can be used in the same way as a modern microcontroller development board - say an Arduino, a Nucleo, or some of the RISCV and ARM dev boards. Basically, write code on a development system and then upload to an SBC. This is a proof of concept of one way of doing this which has only RAM on the board - no rom/eprom/eeprom/flash/whatever. It takes a carefully crafted binary image which is simply generated from a hex file.

The whole point with this homebrew is to get data into the ram before the processor notices it. The lv8153 is a very handy chip, it takes a TTL/CMOS level UART packet and converts that to a parallel output without requiring any clocks; it auto-baud-rates up to about 20kb/s. Flipflop U1A is set by the reset and enables the lv8153s while disabling the 65c02 and holding it in reset. A packet of six bytes sets the address and data lv8153s and the byte written to the data decoder automatically writes to ram. A write to the fourth lv8153 resets U1A and that changes the bus access to the processor and takes it out of reset. It goes to the normal reset vector and takes it from there.

The lv8153s and the 6850 share the same serial line (I use an FTDI usb cable to provide both the data path and power) but run at different rates; once the system boots it programs the 6850 and life proceeds as normal. I included a loop where the UART simply echoes incoming data until it sees a '+' character so that it doesn't start outputing data until the host terminal is configured.

Code:
```
00000000   0D 0A 48 65  6C 6C 6F 72  6C 64 0D 0A  00 A9 03 8D  ..Hellorld......
00000010   00 A0 A9 95  8D 00 A0 20  52 FF 48 20  33 FF 68 C9  ....... R.H 3.h.
00000020   2B D0 F4 A0  00 B9 00 FF  48 20 33 FF  C8 68 D0 F5  +.......H 3..h..
00000030   4C 17 FF 48  AD 00 A0 29  02 C9 02 D0  F7 68 8D 01  L..H...).....h..
00000040   A0 60 AD 00  A0 29 01 C9  01 D0 05 AD  01 A0 38 60  ....)........8
00000050   18 60 20 42  FF 90 FB 60  FF FF FF FF  FF FF FF FF  . B...........
00000060   FF FF FF FF  FF FF FF FF  FF FF FF FF  FF FF FF FF  ................
00000070   FF FF FF FF  FF FF FF FF  FF FF FF FF  FF FF FF FF  ................
00000080   FF FF FF FF  FF FF FF FF  FF FF FF FF  FF FF FF FF  ................
00000090   FF FF FF FF  FF FF FF FF  FF FF FF FF  FF FF FF FF  ................
000000A0   FF FF FF FF  FF FF FF FF  FF FF FF FF  FF FF FF FF  ................
000000B0   FF FF FF FF  FF FF FF FF  FF FF FF FF  FF FF FF FF  ................
000000C0   FF FF FF FF  FF FF FF FF  FF FF FF FF  FF FF FF FF  ................
000000D0   FF FF FF FF  FF FF FF FF  FF FF FF FF  FF FF FF FF  ................
000000E0   FF FF FF FF  FF FF FF FF  FF FF FF FF  FF FF FF FF  ................
000000F0   FF FF FF FF  FF FF FF FF  FF FF 0D FF  0D FF 0D FF  ................
```
[Full schematic available here!](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Barnacle%20Thing/6502_lv8153.pdf)

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Barnacle%20Thing/barnacle1.jpg)

## Catelyn's 6502 Testbed
Sometimes you gotta build a computer to test things for your computer. Catelyn did just that with the 6502 Testbed seen here. At the heart is a 65C02, which is hidden under the address decode board alongside a 65C22 and 32K of RAM (only 16k is accessible in the current configuration). Above that are two ROMs, one is 512k of Flash (though only 32k is currently accessible) and the other is decoder for the 7-segment displays. Over on the bottom right is a 16C550 UART chip, which, along with the address decoding logic board, is removable to allow for more configurability for testing. While it may just be a testbed for something even cooler in the works, it can still "Hellorld!" with the best of them!

Code:
```
W2800: 48 65 6C 6C 6F 72 6C 64 21 0D 0A 00 00
W2000: A9 28 A2 00 20 17 81 60
G2000
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Catemon.jpg)

## CommodoreZ's Cactus
Coming soon!

## Frank's RC2014 Pro
This particular RC2014 Pro was built by the talented Frank, and boy it sure is a looker, especially when it's running a Hellorld! program in CP/M! The RC2014 itself is a beautiful little modular machine with individual cards that plug into a backplane. This particular version is running a Pi Pico VGA terminal module in slot 4, a dual clock module in slot 5, a dual serial module in slot 6, the Z80 CPU module in slot 7, a 64k RAM module in slot 8, a pageable ROM module in slot 9, and a compact flash module in slot 10.

The code for "Hellorld!" is written in assembly and executed through CP/M!

[Click here for more details on the RC2014.](https://rc2014.co.uk/)

[Click here for this specific kit.](https://z80kits.com/shop/rc2014-pro/)

Code:
```
org 100h
bdos equ 005h
start: mvi c,9
lxi d,msg$
call bdos
ret
msg$: db 'Hellorld!$'
end
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/RC2014Pro.jpg)

## Grant Searle's Minimal Chip Count Z80
Back in 2007 Grant Searle released a really elegant design for a minimal chip count Z80 homebrew computer. It uses a Z80 CPU at 7MHz, 8K of ROM
56K of RAM, and a 115200 Baud serial interface. Dadecoza over on the Discord built one of these little gems up and got it running "Hellorld!" Also, not for nothing, that Wyse terminal Dadecoz is using is absolutely stunning! 

For more information on Grant Searle's Z80, [check this link here](http://searle.x10host.com/z80/SimpleZ80.html).

Code:
```
          ORG 0x5000        ; Program start at address 5000H
          LD  HL, message   ; Load memory location of message into HL
nextChar  LD  A,(HL)        ; Read a character from the memory location stored in HL
          CP 0              ; Check if it is the null terminator
          JR Z,done         ; If it is jump to done
          RST  08H          ; Else print the chacter to the screen
          INC  HL           ; Increment HL
          JR nextChar       ; Continue with the next character
done      RET
message   DEFB 0x48         ; 'H'
          DEFB 0x65         ; 'e'
          DEFB 0x6C         ; 'l'
          DEFB 0x6C         ; 'l'
          DEFB 0x6F         ; 'o'
          DEFB 0x72         ; 'r'
          DEFB 0x6C         ; 'l'
          DEFB 0x64         ; 'd'
          DEFB 0x21         ; '!'
          DEFB 0x0D         ; CR
          DEFB 0x0A         ; LF
          DEFB 0            ; Null Terminator
          END
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/GrantSearle.jpg)

## Interis 64
The [Interis 64](https://github.com/interis64) has some pretty impressive specifications for a homebrew:
* Zilog Z80 CPU at 7.4MHz
* 32KB System ROM
* 64KB SRAM
* PS/2 Keyboard Support
* RS-232 Serial Port
* Battery-backed SRAM and Realtime Clock
* Four expansion card slots
The expansion slots in particular are quite neat, priming the system for future expansion. Of course, the most important expansion is running "Hellorld!" which it does with ease!

Code:
```
     ORG  $1000          ; Start address
     LD   HL, Hellorld   ; Load the pointer
     LD   A, $06         ; $06 is the ROM system call for PrintChar
     LD   ($FFFF),A      ; Set the system call ID
Loop:
     LD   A,(HL)         ; Get character at HL
     OR   A              ; Is it $00?
     RET  Z              ; If so, then we're at the end and can return
     RST  $10            ; Execute the ROM system call to print it
     INC  HL             ; Next character
     JR   Loop           ; Continue until $00
Hellorld:
     DB   $0D
     DB   $0A
     DB   "Hellorld!"
     DB   $00
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Cajun%20Cs%20Iternis64/interis64.JPG)

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Cajun%20Cs%20Iternis64/interis64Hex.JPG)

## Jayne's 6502 Homebrew
I always love seeing Hellorld on homebrew systems, and this one is a really clean homebrew! The board itself is based on a Western Design Centre 65C02, clocked at 4MHz (though it can go to 14MHz), along with a 65C22 VIA and 65C51 ACIA for terminal communication. There is 128k of flash ROM (flash is cheap compared to EEPROM), but only the top 20k is actually decoded. Likewise with the RAM, only 40k of the 128k is usable. The 4k in-between AC00-ACFF is for I/O. Address decoding is done by a ATF16V8 programmable logic chip (GAL), and allows the memory map to be changed simply by burning a new GAL.

The firmware is from Daryl Rictor's SBC2 project, with a few tweaks for my memory map. The LCD code is Ben Eater's, though I hope to implement a direct CPU bus connection at somepoint, and maybe have memory mapped text that gets sent during regular interrupts

Code:
```
1000 - A2 FF 9A A9 FF 8D 02 A0 A9 E0 8D 03 A0 A9 38 20 5D 10 A9 0E 20 5D 10 A9 06 20 5D 10 A9 01 20 5D
1020 - 10 A2 00 BD 30 10 F0 07 20 73 10 E8 4C 23 10 60 48 65 6C 6C 6F 72 6C 64 21 00 48 A9 00 8D 02 A0
1040 - A9 40 8D 01 A0 A9 C0 8D 01 A0 AD 00 A0 29 80 D0 EF A9 40 8D 01 A0 A9 FF 8D 02 A0 68 60 20 3A 10
1060 - 8D 00 A0 A9 00 8D 01 A0 A9 80 8D 01 A0 A9 00 8D 01 A0 60 20 3A 10 8D 00 A0 A9 20 8D 01 A0 A9 A0
1080 - 8D 01 A0 A9 20 8D 01 A0 60
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Jayne.jpg)

## John Winan's Z80 Retro!
This Z80 single board computer is specifically designed to be affordable and easy to build. It is exactly 100x100 mm, because both PCBway and JLCpcb offer steep discounts at or below that size. The only SMD parts are the µSD card socket and a 3.3V regulator on the back, but those can be raplaced by a Sparkfun SD card holder. That way, no SMD soldering is required to build the board. It runs a Z80 at 10 MHz, has 512kB of banked SRAM, 128k of Flash ROM (I used an EPROM because I had one), a Zilog SIO for 2 serial ports, a Zilog CTC for programmable baudrates, and a printer port implemented with TTL chips. John ported CP/M 2.2 on it, and I Have ported CP/M 3 to it as a first project in Z80 assembly. It also runs FUZIX, and there are multiple ROM variants for it.

John has a large [Playlist](https://www.youtube.com/watch?v=oekucjDcNbA&list=PL3by7evD3F51Cf9QnsAEdgSQ4cz7HQZX5) where he goes through the whole process of designing and building the board and porting CP/M for it.  

He also created a [GitHub](https://github.com/Z80-Retro) repo for the project with everything you need to get started. [Here](https://makertube.net/w/pdihHKGDx3wFreTeGuhVpu) is me booting my CP/M 3 on it and writing, assembling and linking Hellorld! on it. Couldn't resist the temptation to play around a bit.

Code:
```
org 100h
ld c,9          ; The BDOS print function
ld de,string    ; The string adress
call 5          ; Entry to CP/M BDOS
jp 0            ; Exit through warm boot
string: db 'Hellorld!',10,13,'$'
end
```

![](https://github.com/Nakazoto/Hellorld/assets/18348100/1594a42d-caa1-43d1-9778-9d3f98e43ad3)

![](https://github.com/Nakazoto/Hellorld/assets/18348100/d2461cbd-ee9b-4769-b7af-c1fd6059f35f)

## Kaos116's 6502 Homebrew
This is a really tidy homebrew on a single board. At the heart is a WDC 65C02, and it's supported by an AS7C1024 128k SRAM, AT28C256 256k EEPROM, a UM6551 interface adapter, and a GAL20V8 programmable logic array. There are also three expansion ports added in and (I believe) bit-banged serial input/output. All in all a very neat little homebrew! But, can it "Hellorld!"?

Code:
```
.org $c000
RESET       LDA #$1E                 ;* Init ACIA to 9600 Baud.
                    STA $BF03        ;* Stor in ACIA Control Register
                    LDA #$0B                ;* No Parity.
                    STA $BF02        ;* Stor in ACIA Command Register
                    LDA #<MSG        ;* Get low byte of MSG location
                    STA $2C            ;* Store it for later use
                    LDA #>MSG        ;* Get High byte of MSG location
                    STA $2D            ;* Store it for later use
                    JSR SHWMSG         ;* Show Welcome.
ECHO        AND #$7F                 ;* Change to "standard ASCII"
                    STA $BF00             ;* Send it.
WAIT          LDA $BF01             ;* Load status register for ACIA
                    AND #$10                 ;* Mask bit 4.
                    BEQ WAIT                     ;* ACIA not done yet, wait.
                    RTS                             ;* Done, over and out...
SHWMSG LDY #$0                 ;* Set counter (Y) to zero
PRINT       LDA ($2C),Y             ;* Load character with y offset
                   BEQ DONE             ;* If it's zero we are done
                   JSR ECHO                 ;* Send it out to terminal
                   INY                      ;* Increment Y for next character
                   BNE PRINT         ;* Do it again
DONE       RTS 

MSG         .byte "HELLORLD!",0
NMI:          RTI
IRQ:           RTI
                  .org $FFFA
                  .word NMI
                  .word RESET
                  .word IRQ
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Kaos116.jpg)

## Kulicheg's Omen Alpha
The [Omen Alpha](https://github.com/omenmicro/alpha/tree/master) is a neat little homebrew single board computer as it's based on the 8085 processor. The 80C85 processor is clocked at 1.8432MHz, and the board features 32kB of RAM, 32kB of ROM, a serial interface based on the MC6850 and capable of speeds up to 115,200, three parallel ports based on the Intel 8255, and an application system bus. Kulicheg's version of the board has been equipped with the CP/M upgrade board that brings the little single board computer into a really capable state. But is it capable enough to run "Hellorld!"? You betcha!

Code:
```
            .ORG    8000h 
START:               
            LXI     H,MESSAGE 
            CALL    TXTOUT 
            HLT      
TXTOUT:              
            CALL    WAITOUT 
            MOV     A,M 
            ANI     07Fh
            OUT     0DFh 
            MOV     A,M 
            ANI     80h 
            RNZ      
            INX     H 
            JMP     TXTOUT 
WAITOUT:             
            IN      0DEh 
            ANI     02h 
            JZ      WAITOUT 
            RET      
MESSAGE:             
            .ISTR   "HELLORD!"
```
Hex:
```
8000	21 1F 80 CD 07 80 76 CD 17 80 7E E6 7F D3 DF 7E
8010	E6 80 C0 23 C3 07 80 DB DE E6 02 CA 17 80 C9 48
8020	45 4C 4C 4F 52 44 A1 00 00 00 00 00 00 00 00 00
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/OmenAlpha1.jpg)

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/OmenAlpha2.PNG)

## MAGI-B 2015
This one is unique among the homebrew world for one very big reason, but first, the main specs. It's a Z80 based homebrew running at 1.834MHz with 32k of RAM and ROM and an 8251 USART for serial communication with a terminal. But if you look closely, the text on the screen isn't being printed by serial communication, it's coming from a full on TMS9918 Video Display Processor! The very same VDP used in the venerable TI-99, a system I have [a particular soft spot for](https://youtu.be/VPdfSVC9P4Y). This particular setup uses an SRAM chip to give the 9918 VDP access to 16k of video memory. It also uses a PATA port for mass storage, a PIO for future keyboard support and expansion, as well as an SN76489 for some audio shenanigans that are in the works (another TI chip, so another point from me!). 

Code (this is just the code for the first two letters):
```
LD HL, 0x0800 ;NAME TABLE BASE
LD A, 0x28 ;H
CALL VDP_WRITEADDR
LD HL, 0x0801
LD A, 0x25 ;E
CALL VDP_WRITEADDR
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Magi-B_2015.jpg)

## Maniek86's 6502 
Maniek86 over on the Discord submitted their cool little 6502 homebrew, and it's packing an old-school 6502 at 1MHz, 32 KB of RAM, 2 / 16 KB selectable ROM, an Intel 8255 I/O chip, an integrated keyboard controller, and 3 expansion slots. This computer was mostly made out of scrap salvaged from other broken electronics. The LCD is ST7920 128x64 and is connected to Port A of 8255 via pin header.

Maniek86: "_This one was actually challenging to do as I don't usually do a lot of stuff in assembly (I usually go with C or something else). It was a cool small project that helped me learn more about assembly._" 

[Full schematic available here.](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Maniek86_6502_schem.pdf)

The code is quite long, so only an excerpt is included below.

[Check out this link for the full code listing.](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/maniek86.asm)

Code:
```
...
    LDX #$00            ; RS = 0 (instr)
    LDA #%00001100      ; Display on; cursor off; blink off
    JSR send_byte
    LDA #%00000110      ; Entry mode
    JSR send_byte
    LDA #%00000001      ; Clear display
    JSR send_byte
    ; We are in basic instruction set which is text only, so lets print the "Hellord!"
    LDY #$00            ; String pointer
    @loop:
    LDX #$FF            ; RS = 1 (data)
    TYA                 ; send_byte destroys Y, so we need to save it before loading char
    PHA
    LDA message, Y      ; load char and display it
    JSR send_byte
    PLA                 ; restore Y
    TAY
    LDA message, Y      ; we need to load again char as send_byte destroyed A too
    CMP #$00            ; if end of string, break
    BEQ end
    INY                 ; Increase Y
    JMP @loop
... 
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/maniek86_1.jpg)

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/maniek86_2.jpg)

## MC14500_6502
My solution to this challenge involves using a 1-bit computer based on the Motorola MC14500 Industrial Control Unit to generate 7-bit ASCII characters, which connects to my 6502 based computer via a 6821 Peripheral Interface Adapter (PIA). The MC14500 computer also triggers an Interrupt Request on the 6821, to which the 6502 responds with an Interrupt Service Routine (ISR). The ISR reads the data from the 6821, and saves it to the 6551 Asynchronous Communications Interface Adapter, with the ASCII character values sent to a serial display terminal.

[A full description of the whole project can be found at this link!](http://electronicsadventures.blogspot.com/2023/11/i-follow-usagi-electric-on-youtube.html)

The image below shows the MC14500 computer (breadboard based), connected to the 6502 computer.

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/MC6502_3.jpg)

The image below shows the MC14500 computer on breadboard with the output register LEDs indicating an ASCII code, actually uppercase H.

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/MC6502_2.jpg)

The image below shows the serial terminal displaying 'Hellorld!'

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/MC6502_1.jpg)

## Makarcz's 6502 Kit, MOS-6502 based SBC from eBay (kswichit)
The 6502 Microprocessor Kit is designed for self-learning the low level programming of 6502 CPU. Kit provides 32kB RAM for testing the 6502 instruction directly. The monitor program provides functions for memory examining, user registers for saving CPU status, insert/delete byte, and single step running.

Hardware features:

* CPU: 6502, 8-bit Microprocessor @1MHz clock
* Memory: 32kB RAM, 16kB EPROM
* Decoder chip: GAL16V8 PLD 
* Display: 6-digit 7-segment LED
* Keyboard: 36 keys
* RS232 port: 2400 bit/s
* Debugging LED: 8-bit GPIO1 LED
* SystemTick: 10ms tick
* Text LCD interface: direct CPU bus interface text LCD
* Expansion header: 40-pin header

To see the eBay listing, click [here.](https://www.ebay.com/usr/kswichit)

More technical details: User's Manual, Hardware schematic, Program examples, please visit
https://kswichit.net/6502/6502.html

Code:
[Github](https://github.com/makarcz/Hellorld/blob/main/Others/hellord6502Kit.asm)
```
:180200004C71024D4F532036353032204B69740048656C6C6F726C64CD
:18021800210048AD02902980D0F96860201A028D009060201A028D0169
:180230009060201A02A90120240260A938202402A90C202402203202C4
:18024800A200A000205002608AC900D0089818698020240260C901D086
:1802600008981869C02024026060201A02202B0260203B02A200BD03F7
:1802780002F006206A02E8D0F5A000A201205002A200BD1002F0062001
:070290006A02E8D0F500004E
:05030000203B0200009B
:00000001FF
```

![](https://github.com/makarcz/Hellorld/blob/main/Others/make6502Kit.png)
![](https://github.com/makarcz/Hellorld/blob/main/Others/6502KitHellord.JPG)

## Makarcz's, modern KIM-1 replica 

Check out [the seller's page](https://www.tindie.com/products/tkoak/pal-1-a-mos-6502-powered-computer-kit/) and also [KIM-1 and KIM clones manuals/resources, including PAL-1.](http://retro.hansotten.nl/6502-sbc/kim-1-manuals-and-software/kim-replicas-and-clones/pal-1/)

Code:
[Github](https://github.com/makarcz/Hellorld/blob/main/Others/PAL1_hellorld.asm)

MOS hex dump:
```
;1802004CB202F6F9B8B8BFD0F9B8B8BFD0B8B8B8BFD0B8DEB8BFD01194
;180218B8DE00BFD0B8DE00F3D0B8DE00F3F7B8DE00F3F7B8DE00F31039
;180230F7B8C000F3F7B8C086F3F7B8C08600F7B8C0860000B8C0860F7C
;180248000000C086000000008600000000F600000000F6F90000000513
;180260F6F9B80000F6F9B8B800F6F9B8B8BFAA090B0D0F111300040BA0
;180278FF8A489848AE7702A0FF88D0FDCAF002D0F668A868AA60A20F04
;18029000AC76028E4017BD70028D4217B903028D4017A9018D7702081A
;1802A8207902C8E8E006D0E660A97F8D4117A9008D7602A9308D780BA2
;1802C002208F02CE7802D0F8EE7602EE7602EE7602EE7602EE76020B9B
;1002D8EE7602AE7602BD0302C9AAF0D238B0D40929
;00
```

![](https://github.com/makarcz/Hellorld/blob/main/Others/PAL1_HellorldMakeAndPtpListing.png)
![](https://github.com/makarcz/Hellorld/blob/main/Others/PAL1_HellorldScroll.gif)

## MKHBC-8-R2, MOS 6502 based system
This is a generic purpose MOS 6502 based homebrew micro designed and built by Makarcz. The system's name acronym stands for "MK's Homebrew Computer - 8 bit - Revision 2". The system is intended as a hobbyist computing / microcontroller expandable platform. The CPU of choice is MOS 6502 compatible microprocessor. The design is a passive backplane multiboard computer. Backplane consist of 2 buses:

* Non-buffered 3-slot CPU bus with all signals exposed for CPU, RAM and graphics cards.
* Buffered 4-slot I/O expansion bus for other peripherals.

Console I/O is implemented over a serial port / UART (9600 baud) and a custom homebrew character terminal device ([PropTermMK](https://github.com/makarcz/proptermmk)) built around Parallax Propeller microcontroller with added mass storage on a SD card. File I/O is impelemented over the same serial port communication channel as console I/O with a custom protocol called SDSAP - SD (card) Serial Access Protocol. It is slow, but it works and there was no need to implement a fully blown file system in MOS 6502 assembly (something that the author didn't find as a fun activity at the time, he preferred messing up with the SPIN code on the Propeller instead) - Propeller based PropTermMK device takes care of the file storage in its own firmware.
System boots to a rudimentary operating system, which is a simple command processor / monitor kind of program.
It consists of two parts: 
1) A firmware, written fully in MOS 6502 assembly language, which consists of a command interpreter, monitor program, low level real-time clock driver, bootstrap sequence, memory check / banked RAM detection, serial port / UART driver, interrupt service code, file I/O (requires PropTermMK) and a jump table,
2) A ROM library, written in C (CC65 compiler) selection of system functions for date/time setup and presentation, memory dump, binary file loader, string I/O, memory copying / initialization and 16-bit multiplication. These functions are accessed from the calling code in a similar fashion as implemented in CP/M OS - user sets up a number of system function to be called and its parameters in the shared memory section, then there is a single (always the same) entry point / address to call to execute that function.

Other features (as of today - 11/22/2023):

* Real Time Clock with non-volatile battery backed SRAM for BIOS settings (DS1685).
* Banked RAM (128 kB: 16 kB x 8).

Memory Map.

* $0000 - $7FFF: Base RAM, 32 kB.
* $6000 - $7FFF: Optional Video RAM, 8 kB (shared with the base RAM space).
* $8000 - $BFFF: Banked RAM, 16 kB space x 8 banks = 128 kB.
* $C000 - $C7FF: I/O space, 8 slots x 256 Bytes = 2 kB.
* $C800 - $FFFF: EPROM, 14 kB.

In the works (as of 11/22/2023):

* Parallel I/O card - testing a prototype on the breadboard.
* GPU card - design phase.
* New mobo - being assembled using point-to-point soldering technique.

Plans (as of 11/22/2023):

* Add sound.
* Add more proper file I/O and direct access to a mass storage device.

Code (hellorld):
```
8000 : A9 0C 85 E0 A9 80 85 E1 20 F6 FF 60 48 65 6C 6C
8010 : 6F 72 6C 64 21 0D 0A 00 00 00 00 00 00
```

[Full system design and code on github.](https://github.com/makarcz/mkhbc8rx) (note - as of 11/22/2023, the code published on github is not up to date with above description - there is no file I/O / SDSAP code published, author plans to do it very soon, holding off updates due to some recent design changes coming to the system)

![Full view of the system.](https://github.com/makarcz/Hellorld/blob/main/Homebrews/MKHBC-8-R2_fullview.JPG)
![Populated backplane view.](https://github.com/makarcz/Hellorld/blob/main/Homebrews/MKHBC-8-R2_backplane.JPG)
![The making of the "hellorld" program on MKHBC-8-R2.](https://github.com/makarcz/Hellorld/blob/main/Homebrews/MKHBC-8-R2_hellorld-is-born.JPG)

[Check out the running of hellorld program on MKHBC-8-R2 on Youtube.](https://youtu.be/kRwa0bQSEtg)

## MSpeculatrix's Zolatron64
The Zolatron64, designed and built by the very capable MSpeculatrix, is easily one of the most beautiful homebrews I've seen yet.  But it's no slouch from a hardware perspective either. Here's a breakdown of each card:
* CPU board: 65C02 processor; AS6C62256 32KB RAM chip; AT28C256 EEPROM (32KB in use); 1MHz oscillator; reset button
* GPIO board: 65C22S VIA, providing 16 general-purpose I/O (GPIO) connections, timers and more
* Serial board: 6551 ACIA to provide a serial connection which is used as main I/O
* Dual UART board: NXP SC28L92 chip to provide two UARTs for serial applications (replaced by the Serial board)
* Raspberry Pi board: Raspberry Pi Zero 2W which provides a serial console and mass storage
* Parallel printer board: 65C22 VIA providing a Centronics compatible 25-pin connector for hooking up to a dot matrix printer
* Extended memory board: 128KB SRAM chip, available to the computer as 16 8KB banks.

That's all well and good, but can it Hellorld? You bet it can! 

Here's the code using a command to directly poke bytes and get it printing!
```
! 2000 A2 00 BD 11 20 F0 07 20 1E FF E8 4C 02 20 4C 0E
! 2010 20 48 45 4C 4C 4F 52 4C 44 21 10 00
JMP 2000
```
[Or, check the full assembly code here!](https://github.com/mspeculatrix/Zolatron64/blob/Dev/APPS/HELLORLD/HELLORLD.asm)

[ Check out this website for more information on the Zolatron64!](https://mansfield-devine.com/speculatrix/projects/zolatron-64-6502-homebrew-microcomputer/)

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Zolatron64.jpg)

## Pngwen's 1802 Membership Card
The [1802 Membership Card](https://www.sunrise-ev.com/1802.htm) is a really cool little homebrew that is a recreation of the old Popular Elf Computer repackaged to fit in an Altoids tin. It features an 1802 microprocessor, up to 64k bytes of memory, 22 bits of I/O, clock, reset, and power supply circuits, plus a supercapacitor to maintain memory contents without power. Pengwen built up one of these membership card computers and [outlined the process here](https://pngwen.sdf.org/2022/09/11/1802-membership-build.html), but once it was up and running, it was time to do the most important computing in the world - running "Hellorld!" Pengwen went above and beyond though and hand wrote the code for it!

[More info on Pengwen's "Hellorld!" program here](https://pngwen.sdf.org/2023/10/28/hellorld-1802.html).

Code:
```
F8 00 B3 B4 E3 F8 2D A4 F8 A2 0A 35 0B 34 0D 84 A3 F8 06 A2 3C 14 64 34 17 F0 3A 1F F8
2D A3 22 82 3A 14 25 85 3A OF 14 04 32 35 30 08 48 45 4C 4C 4F 52 46 4C 44 20 20 00
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/1802_boards.jpg)

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/1802_running.gif)

## PixelBrush's PIX80
The PIX80 is a very cool little homebrew designed by PixelBrush. It's designed to be as simple as possible so anyone can get their own version of it up and running using a minimum number of chips. It's helping to break down the barrier of entry for homebrews, and that makes it very special in my book! At it's core, it just needs a Z80 based CPU, 32k of ROM and 32k of RAM, but there are several working and planned peripherals like an LCD display, PS/2 keyboard port, RS-232, VGA and more.

[Check out PixelBrush's Wiki on the PIX80 here!](https://github.com/OfficialPixelBrush/Pix80/wiki)

[There's a few videos up on Youtube about the homebrew here!](https://www.youtube.com/playlist?list=PL2TEgXwpSFIoTt8jV052S2-uTyImZ0Mm-)

Code: 
```
3E 38 D3 00 3E 38 D3 00 3E 38 D3 00 3E 38 D3 00
3E 0C D3 00 D3 00 3E 01 3E 06 D3 00 3E 80 D3 00
DD 21 00 00 DD 7E 33 FE 00 28 07 D3 01 DD 23 C3
24 00 76 48 65 6C 6C 6F 72 6C 64 21 00
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/PIX80.jpg)

## Test_Nuke's Z80 Breadboard Computer
This is a very cool homebrew in that it is fully on breadboard’s, drawing inspiration from Ben Eater’s series. However, instead of a 6502, this one uses a Z80, PIO, CIA, 32k SRAMs, and an AT28C256 ROM. Ben Eater wasn’t the only inspiration however, the RC2014 also lent a hand. Clocked at 1 MHz, it’s a pretty impressive little breadboard homebrew. The million dollar question though is “can breadboards ‘Hellorld’?” And the answer is a resounding yes! The code is quite long, coming in at 351 lines, but it’S beautifully baremetal.

Here is a small snippet of code:
```
...
000286  0111                ;Set port B as outputs
000287  0111                LCDPIO_SET_B_OUT
000288  0111  3E CF         	ld a, LCDPIO_Mode3
000289  0113  D3 03         	out (LCDPIO_B_Command), a
000290  0115  3E 00         	ld a, LCDPIO_Mode3OUT
000291  0117  D3 03         	out (LCDPIO_B_Command), a
000292  0119  C9            ret
000294  011A                ;Set port B as inputs
000295  011A                LCDPIO_SET_B_IN
000296  011A  3E CF         	ld a, LCDPIO_Mode3
000297  011C  D3 03         	out (LCDPIO_B_Command), a
000298  011E  3E FF         	ld a, LCDPIO_Mode3IN
000299  0120  D3 03         	out (LCDPIO_B_Command), a
000300  0122  C9            ret
000302  0123                ;Transmit to port a
000303  0123                LCDPIO_A_OUT
000304  0123  D3 00         	out (LCDPIO_A_Data), a
000305  0125  C9            ret
...
```
Full code available at [this link](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/TestNuke/testnuke.asm).

![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/TestNuke/TestNuke.jpg)

## Tholin's 2650
I love homebrew computers, but I love homebrew's that use weird, unconventional chips even more, and Tholin's computer is the perfect embodiment of that. At the heart of the machine is a Signetics 2650, an 8-bit microprocessor from 1975 that has some pretty weird design elements, especially when it comes to addressing. With comparatively so few of them actually made it's really awesome to see one of them being put to use in a homebrew! Tholin goes in to a lot more detail on this quirky chip and their entire homebrew system at the link below, but the real question is "Will it Hellorold!"? You bet!

[More on Tholin's 2650 Homebrew here!](https://tholin.dev/2650/)

Code:
```
05 FF 0D 31 0C 14 F0 3F 97 FA 1B 76 48 65 6C 6C
6F 72 6C 64 21 0D 0A 00
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/Tholin.jpg)

## ZephyrZ80's BBZ80
This is a cool little Homebrew built by ZephyrZ80. If the name of the homebrew and the name of the mad scientist who built it didn't give it away, it's a Z80 based computer running at 10MHz with 32KB of SRAM, 8KB of NVRAM, and a Z85C30 SCC acting as a UART connection for input and output. What's really cool though is it's all currently living on a breadboard, and I always love seeing breadboard computers!

Code:
```
8000: 21 0C 80 7E A7 28 04 D7 23 18 F8 CF 0D 0A 48 45
8010: 4C 4C 4F 52 4C 44 21 00 1A 1A 1A 1A 1A 1A 1A 1A
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Homebrews/BBZ80.jpg)
