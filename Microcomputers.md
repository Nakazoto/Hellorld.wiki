# Hellorld! on Microcomputers

## SWTPC 6800
The SWTPC is a brilliant little machine built by a company out of San Antonio (being a Texan, I may be a bit biased), but my good buddy David is slowly bringing one of his SWTPCs back to life, and of course, the best way to test a machine out is by punching in "Hellorld!" The code from 0x0000 to 0x000D is the ASCII representation of "Hellorld!" and from 0x000E to 0x0016 is the actual program, which just runs a ROM subroutine to print characters to the terminal until it sees "04."

Code: 
```
$M 0000 0D 0A 48 45 4C 4C 4F 53 4C 44 21 0D 0A 04 CE 00 00 BD E0 7E BD E0 E3
$J 000E
```
![](https://github.com/Nakazoto/Hellorld/blob/main/Microcomputers/SWTPC_Hex.jpg)

## The Wangwriter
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

## Intel 8088 (and compatibles)
The Microcomputer we all know and love - it simply needs no introduction, Intel's very own 8088.
This code here is designed to be run as a (floppy) boot-sector, about as bare metal as reasonably possible.
We start at `0x7C00` for our text segment, while poking the (color) VGA memory at `0xB800` directly.
The padding until offset `0x1FD` is truncated and is simply followed by the magic boot-sector byte `0x55AA`.
Write this to your own floppy for some boot time shenanigans! 

Code:
```
a1 2b 7c 8e c0 31 ff 31 c0 ab 81 ff d0 07 7e f9
be 21 7c bf c6 07 b4 0f ac ab 3c 00 75 fa eb fe
f4 48 45 4c 4c 4f 52 4c 44 21 00 00 b8 00 00 00
```

```asm
          org 0x7C00                     ; bootsector is copied to 7C00 by BIOS

          mov ax, [VGAMEM]               ; set the top of VGA memory
          mov es, ax                     ; copy into the segment register
          xor di, di                     ; we will be using ES:DI for writing
          
          xor ax, ax                     ; clear AX
CLS:      stosw                          ; copy AX to ES:DI, inc DI
          cmp di, 0x7D0                  
          jle CLS                        ; are we less than 80*25?

          mov si, MESSAGE                ; string start byte pointer
          mov di, 0x7C6                  ; start at row 12, col 71
          mov ah, 0xF                    ; set color 7, high intensity
PRINTS:   lodsb                          ; load byte from SS:SI into AL, inc SI
          stosw                          ; copy AX to ES:DI, inc DI

          cmp al, 0                      
          jne PRINTS                     ; have we printed the entire string?

DONE:     jmp DONE
          hlt                            ; end

MESSAGE:  db "HELLORLD!",0               ; message to display
VGAMEM:   dw 0xB800                      ; top of (color) VGA Textmode 

          times 0x1FE - ($ - $$) db 0    ; pad a maximum of 510 bytes          
          dw 0xAA55                      ; place magic bootsector token

          times 0xB3E00 - ($ - $$) db 0  ; pad to 720KB
```


![8088](https://github.com/Nakazoto/Hellorld/assets/321592/ce0f568f-ab34-4d31-a05c-19565505978a)

## SAGE II 68000 (later known as Stride)
This is a Motorola 68000 microcomputer from 1982 that my friend Dick Lord recently gave me explore for the nostalgia 80's computing. It has BASIC, Pascal, Fortran 77, and Modula-2, all of which I learned to program before I finished college. The first computer I owned was a Z80-based CP/M machine so as much as that operating system is still bizarre to me, at least it's familiar. This video seemed like a really good excuse to break out those rusty machine language programming skills and have some fun. We booted the 40 year old CP/M 68K disks with NO errors and the machine runs like a champ. I have since found a box of sealed, unopened floppy disks on Amazon (of course) and started making backups. I have also found backups on the internet but I currently have no way of making physical disks because I don't have any other machines with a 5-1/2" floppy drive.

![SAGE-II](https://github.com/Nakazoto/Hellorld/assets/22845408/ca4ccae7-813d-4f63-af06-1190bc0dd7f3)

I did two versions of the code, the first uses a BIOS call to print to the terminal and the second uses the CP/M BDOS function to do the same thing...I just wanted to understand how do that in assembly...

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

