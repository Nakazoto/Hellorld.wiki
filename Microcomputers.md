# Hellorld! on Microcomputers
This is a page dedicated to seeing "Hellorld!" run on Microcomputers. The classification of microcomputer can sometimes get a little blurry, but we'll try to stick with what is traditionally considered a micro here. Listings are in alphabetical order.

Quick links:
| | | | |
| ------------------ | ------------------ | ------------------ | ------------------ |
| [DEC Rainbow](https://github.com/Nakazoto/Hellorld/wiki/Microcomputers#dec-rainbow) | [NABU](https://github.com/Nakazoto/Hellorld/wiki/Microcomputers#nabu) | [Northstar Advantage](https://github.com/Nakazoto/Hellorld/wiki/Microcomputers#northstar-advantage) | [SAGE-II 68000](https://github.com/Nakazoto/Hellorld/wiki/Microcomputers#sage-ii-68000-later-known-as-stride) |
| [SWTPC 6800](https://github.com/Nakazoto/Hellorld/wiki/Microcomputers#swtpc-6800) | [TI-99/4](https://github.com/Nakazoto/Hellorld/wiki/Microcomputers#ti-994) | [Wangwriter](https://github.com/Nakazoto/Hellorld/wiki/Microcomputers#wangwriter) | | 

## DEC Rainbow
I don’t think DEC would be too happy with us calling the Rainbow a rare machine as they made an absolute ton of them. But, as a fellow Rainbow owner, I couldn’t help but love to see Mechafinch get “Hellrold!” running on their Rainbow. So, I think we can squeeze the Rainbow into this list simply because it makes me smile! This particular code was written in the DOS debug prompt.

Code:
```
0100      mov dx, 0200
0103      mov ah, 09
0105      int 21
0107      mov ah, 4c
0109      int 21

0200      db "Hellorld!",0d,0a,"$"
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Microcomputers/Rainbow.jpg)

## NABU
Initially, I thought getting "Hellorld!" to run on a NABU would be fairly trivial, but turns out, it's far more intense than I was expecting! I'll let Atkelar explain:

"The code runs as boot code, pretty much as a stripped down version of the "Hardware-Testcode/FirstSteps" in [my modem project](https://github.com/Atkelar/nabunet). The modem PCB you can see in the picture between the Nabu and keybaord is homebrew, because it doesn't have any storage device on its own. It was supposed to boot via a cable TV modem and provide a sort of "Teletext" (that's what we call it around here) with a bit enhanced features. It only contains a small 4k boot ROM that has enough smarts for a bit of hardware checking and requesting an actual program from the modem. My code inside the modem mimics the required responses to transfer the Z80 assembly compiled code into the RAM, where it gets executed from the boot ROM. Since the video display is based on a TMS9918A chip, there is no built in character set. The ROM comes with "upper case only" letters; the lower case ones form the NABU logo on the splash screen. I am calling the "print" routine that the boot ROM provides to print out the "HELLORLD!" message."

Code:
```
org 0140Dh      ; OS Entry point is 0140Fh, but binary is loaded to 0140Dh...

defw 0          ; ...so we need filler bytes for alignement

program_entry_point:        ; the boot ROM jumps here after loading the code.

    ld hl, hellorld_msg_1
    call 056bh              ; "print" method in boot rom;

    halt                    ; Interrupts are disabled, so halt should stop perpetually.
    jr program_entry_point  ; loop, just in case, but halt should stop us.


;   NABU ROM "print" method expects the number of characters, screen RAM offset (2-bytes)
;   followed by the text. The character set is set up by the ROM initially;

hellorld_msg_1:
defb 9              ;   the number of characters to print
defw 02f8h          ;   the screen RAM offset (40*line+column)
defb "HELLORLD!"    ;   our text message.
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Microcomputers/NabuWAtkelarModemHellorld.jpg)

## Northstar Advantage
The Northstar Advantage was released in 1982 and came packing with the NorthStar 5-1/4 floppy disk sub-system, a high-resolution display, a Z80 with optional 8088 co-processor card, 64k of RAM (expandable up to 256k). Much like the DEC Rainbow, this was a true tri-boot system that could boot CP/M, NS-GDOS, or MS-DOS. Unfortunately, also like the Rainbow, the 8088 co-processor card wasn’t compatible with other PC-DOS versions, and not very much software was developed for the system. However, where we’re going, we don’t need no stinking software, we have assembly!

Sage wrote a bare-metal version of “Hellorld!” that runs on the Z80 processor along with an NS-GDOS version that runs on the Z80 processor. 

[Check this link for Sage’s Github on the project](https://github.com/sage-etcher/nsadv-hellorld/tree/main).

Code:
```
COUT      EQU       0F80DH
RESTART   EQU       0F828H

          ORG       00000H
          LXI       D,MSG
          CALL      PRINT
          CALL      RESTART
          HLT
PRINT:
          LDAX      D
          CPI       0
          RZ
          MOV       B,A
          MVI       A,0
          CALL      COUT
          INX       D
          JMP       PRINT
MSG:
          'HELLORLD!',0DH,0AH,0
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Microcomputers/Northstar.jpg)

## SAGE II 68000 (later known as Stride)
This is a Motorola 68000 microcomputer from 1982 that my friend Dick Lord recently gave me (ecwhitney42) to explore for the nostalgia of 80's computing. It has BASIC, Pascal, Fortran 77, and Modula-2, all of which I learned to program before I finished college. The first computer I owned was a Z80-based CP/M machine so as much as that operating system is still bizarre to me, at least it's familiar. [This video](https://youtu.be/gQ6mwbTGXGQ) seemed like a really good excuse to break out those rusty machine language programming skills and have some fun. We booted the 40 year old CP/M 68K disks with NO errors and the machine runs like a champ. I have since found a box of sealed, unopened floppy disks on Amazon (of course) and started making backups. I have also found backups on the internet but I currently have no way of making physical disks because I don't have any other machines with a 5-1/2" floppy drive.

![SAGE-II](https://github.com/Nakazoto/Hellorld/assets/22845408/ca4ccae7-813d-4f63-af06-1190bc0dd7f3)

I did two versions of the code, the first uses a BIOS call to print to the terminal and the second uses the CP/M BDOS function to do the same thing. I just wanted to understand how do that in assembly.

AS68 BIOS version
```
* Hellorld
* by Erich Whitney
* October 2023
* Sage II
* CP/M AS68 BIOS Version
                .text
                .globl  _init
_init:  lea     txtstr,a0
loop:   move.b  (a0)+,d0
        beq     lend
        trap    #10
        bra     loop
        lend:   rts
txtstr: .dc.b   "Hellorld!",13,10,0
        .end
```

Code: 
```
41F8 000E 1018 6704 4E4A 60F8 4E75
4865 6C6C 6F72 6C64 210D 0A00
```

AS68 BDOS Version
```
* Hellorld
* by Erich Whitney
* October 2023
* Sage II
* CP/M 68K BDOS Version
                .text
                .globl  _init
_init:  lea     txtstr,a0
loop:   move.b  (a0)+,d1
        beq     lend
        move.w  #$2,d0
        trap    #2
        bra     loop
        lend:   rts
        .data
txtstr: .dc.b   "Hellorld!",13,10,0
        .end
```

Code: (note in this version the second word of the code has to be edited to point to the data segment wherever it gets stored in memory)
```
.text
41F8 0000 1218 6708 303C 0002 4E42 60F4 4E75  
.data
4865 6C6C 6F72 6C64 210D 0A00
```
![Hellorld-Screenshot](https://github.com/Nakazoto/Hellorld/assets/22845408/5215ebee-64e2-4edb-8747-1b703a250a38)

## SWTPC 6800
The SWTPC is a brilliant little machine built by a company out of San Antonio (being a Texan, I may be a bit biased), but my good buddy David is slowly bringing one of his SWTPCs back to life, and of course, the best way to test a machine out is by punching in "Hellorld!" The code from 0x0000 to 0x000D is the ASCII representation of "Hellorld!" and from 0x000E to 0x0016 is the actual program, which just runs a ROM subroutine to print characters to the terminal until it sees "04."

Code: 
```
$M 0000 0D 0A 48 45 4C 4C 4F 53 4C 44 21 0D 0A 04 CE 00 00 BD E0 7E BD E0 E3
$J 000E
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Microcomputers/SWTPC_Hex.jpg)

## TI-99/4
This one is in clear violation of the rule expressing a desire for a unique machine, but here me out. The original TI-99/4 is actually quite a rare machine, with only around 20,000 ever made before they were upgraded to the TI-99/4A. The TMS-9900 16-bit processor is also a gem of a CPU as it's a full-fledged minicomputer CPU stuffed inside a very compromised microcomputer design. 

I actually have a full series on bringing this machine up at [this link here](https://youtube.com/playlist?list=PLnw98JPyObn0XjXzHHWr2p4_a2zBT3KYR&si=itYcMuix5SxG1oW6)!

Code:
```
7D00 02E0 70B8      LWPI >70B8          ; Load memory area for registers
7D04 04C0           CLR R0              ; Load zero in register 0
7D06 0201 2000      LI Rl,>2000         ; Load ASCII space [>20] in left byte Rl
7D0A 0420 6024 LP   BLWP @>6024         ; Print the blank
7D0E 0580           INC R0              ; Increase the screen printing position
7D10 0280 0300      CI R0,768           ; Compare to first place beyond screen
7D14 11FA           JLT LP              ; Jump to LP if less than
7D18 0200 012A      LI R0,298           ; Load screen printing position
7D1C 0201 7D28      LI R1,TX            ; Load position of text in memory
7D1E 0202 0009      LI R2,9             ; Length of text: nine bytes
7D22 0420 6028      BLWP @>6028         ; Print text on screen
7D26 10FE           JMP$                ; Create endless loop 
7D28           TX   TEXT 'HELLORLD!'    ; Text to be displayed
7D28 48 45 4C 4C 4F 52 4C 44 21
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Microcomputers/TI99.jpg)

## Wangwriter
The Wangwriter is a really interesting system because it's actually a full-fledged Z80 based computer with 96k of RAM masquerading as a word processor. However, without the system disk, the machine is essentially OS-less, making it just a very pretty paperweight. That is, unless you get crafty and take an archive disk, which has a "Not a System Disk" routine at the beginning of it, rewrite some bits and get it to print "Hellorld!" The code to get this done is actually quite intense, and we still have a lot to learn about the system, but it's going to be a properly fun project to dive into!

[Check out more on the Wangwriter here.](https://github.com/Nakazoto/WangWriter5503/wiki)

Code:
```
C3 31 02 48 45 4C 4C 4F 52 4C 44 21 00
02 31 00 02 CD 56 02 01 03 02 C5 11 00 F6 01 11 00 CD 7D 02 01 14 02 C5 11 00 F7 01 1A 00 CD 7D 
02 C3 51 02 FB 76 3E 80 D3 03 D3 4E D3 4A D3 4E 3E 63 D3 40 3E 26 D3 41 3E 55 D3 42 3E D7 D3 43 
3E 14 D3 44 3E 1F D3 45 3E 17 D3 46 C9 E1 E3 78 B1 28 02 ED B0 C9
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Microcomputers/Wangwriter.jpg)