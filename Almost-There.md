# Almost There!
This is a collection of entries that are close to meeting the guidelines, but not quite there. There is some epic code in here, and perhaps you can get it running on a unique machine to bring it up fully! Entries are in alphabetical order.

Quick links:
| | | | |
| ------------------ | ------------------ | ------------------ | ------------------ |
| [Apple II](https://github.com/Nakazoto/Hellorld/wiki/Almost-There#apple-ii) | [Bally Astrocade](https://github.com/Nakazoto/Hellorld/wiki/Almost-There#bally-astrocade-home-console) | [Intel 8088](https://github.com/Nakazoto/Hellorld/wiki/Almost-There#intel-8088-and-compatibles) | [Intel x86 Assembly](https://github.com/Nakazoto/Hellorld/wiki/Almost-There#intel-x86-assembly) | 
| [Oscilloscope (Analog)](https://github.com/Nakazoto/Hellorld/wiki/All-the-Things#oscilloscope-analog) | [PDP-12](https://github.com/Nakazoto/Hellorld/wiki/Almost-There#pdp-12) | [Sega SG-1000](https://github.com/Nakazoto/Hellorld/wiki/Almost-There#sega-sg-1000) | [TI-83 Plus](https://github.com/Nakazoto/Hellorld/wiki/Almost-There#ti-83-plus) |

## Apple II
The Apple II itself is not exactly a rare or unique machine, but I'm a sucker for a fully kitted out original machine. An early Apple II with Sanyo VM-2409 and proper disk drive (essentially recreating the original Apple II ad from 1977) could definitely find a place! If you happen to have this exact setup, Mouse over on the Discord has written some excellent code that could work on it!

![](https://github.com/Nakazoto/Hellorld/blob/main/Almost%20There/Apple21.jpg)

![](https://github.com/Nakazoto/Hellorld/blob/main/Almost%20There/Apple22.png)

# Bally Astrocade Home Console
The Bally Astrocade is defintiely a weird/unique system, and it absolutely can "Hellorld!" However, we don't quite have the original hardware at hand. Commander Dave over on the Discord modified some original code by Adam Trionfo on the who runs the  https://ballyalley.com/ website and the Bally Astrocade discussion group at https://groups.io/g/ballyalley, among  other interesting things.

Code:
```
INCLUDE "HVGLIB.H"
        ORG    $2000    ; First byte of Cartridge
        DB     "U"      ; User System Sentinel 
        DW     MENUST   ; Next menu link
        DW     PRGNAM   ; Address of title for program
        DW     PRGST    ; Jump here if prog is selected
; Main Program
PRGST:  DI
        SYSTEM (INTPC) 
        DO     (SETOUT)
        DB     $B0        ; Vertical Blanking Line
        DB     $2C        ; Left/Right Color Boundary
        DB     $08        ; Interrupt Mode
        DO     (COLSET)
        DW     COLTAB     ; Color Table
        DO     (FILL)
        DW     NORMEM     ; Destination
        DW     4000D      ; Bytes to move
        DB     $00        ; Background color
        DO     (STRDIS)
        DB     0          ; X coordinate
        DB     0          ; Y coordinate
        DB     $0C        ; Options
        DW     STRING     ; Address of string to display
        EXIT
LOOP:   NOP
        JP     LOOP       ; Infinite loop
; Color Table #1
COLTAB: DB     $00        ; Color 3 Left  - Black
        DB     $5A        ; Color 2 Left  - Red
        DB     $77        ; Color 1 Left  - Yellow
        DB     $07        ; Color 0 Left  - White
        DB     $00        ; Color 3 Right - Black
        DB     $5A        ; Color 2 Right - Red
        DB     $77        ; Color 1 Right - Yellow
        DB     $07        ; Color 0 Right - White
PRGNAM: DB     "DISPLAY STRING"
        DB     $00        ; End String
STRING: DB     "HELLORLD!"
        DB     $00        ; End string
        ORG    $2FFF
        DB     $00        ; Last byte of 4K Cart
        END
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Almost%20There/BallyAstrocade.jpg)

## Intel 8088 (and compatibles)
The Microcomputer we all know and love - it simply needs no introduction, Intel's very own 8088. This code here is designed to be run as a (floppy) boot-sector, about as bare metal as reasonably possible. We start at `0x7C00` for our text segment, while poking the (color) VGA memory at `0xB800` directly. The padding until offset `0x1FD` is truncated and is simply followed by the magic boot-sector byte `0x55AA`.

Write this to your own floppy for some boot time shenanigans! 

Code:
```
a1 2b 7c 8e c0 31 ff 31 c0 ab 81 ff d0 07 7e f9
be 21 7c bf c6 07 b4 0f ac ab 3c 00 75 fa eb fe
f4 48 45 4c 4c 4f 52 4c 44 21 00 00 b8 00 00 00
```

Assembly:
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

## Intel x86 Assembly
Like the 8088, this is for x86 based machines and written by the very capable Alice. It's great code, just looking for a unique machine or homebrew to run on!

Code:
```
org 0x7c00
bits 16

main:
    cli
    cld
    xor ax, ax
    mov ds, ax
    mov ah, 0x0e
    mov si, string

loop:
    lodsb
    or al, al
    jz hltloop
    int 0x10
    jmp loop

hltloop:
    hlt
    jmp hltloop

string:
    db 'Hellorld!',0

times 510-($-$$) db 0
dw 0xAA55
```

## Oscilloscope (analog)
An analog oscilloscope isn't a computer but it does have a CRT and thus it can display Hellord. This series of coordinates was painstakingly made by hand-tracing points in Inkscape and then cleaning it up in a spreadsheet. When converted to WAV sample data and connecting the analog output to the X-Y inputs on an oscilloscope the vector graphic is displayed.

![Hellord displayed on oscilloscope](https://github.com/eDoc2020/hellord-xyscope/raw/main/hellord-on-hitachi-scope.jpg)

More details and the actual file on eDoc2020's [project page](https://github.com/eDoc2020/hellord-xyscope). David, you are free to copy it to your repo if desired.

-Dave: Unfortunately, the links appear to be broken and the repository linked doesn't appear to exist. Once we hunt down the right links, I'll move this over to "All the Things!"

## PDP-12
SpaceHobo over on the Discord did some pretty amazing work getting "Hellorld!" to run a PDP-12! Unfortunately, we haven't managed to get this to run on the real deal germanium just yet. If anyone out there has a PDP-12, give this a go!

[Full code with comments available here](https://zork.net/git/SpaceHobo/hellorld-pdp12)!

Code:
```
/ helrld.pa, by Nick Moffitt <nick@zork.net>

	LINC=6141	/ Instruction to switch to LINC mode
	PDP=2		/ Instruction to switch back to PDP-8 mode

	HORIZ=1		/ LINC register 1, for horizontal position
	HALFCH=2	/ LINC register 2, points to each half of character

	*200		/ Standard starting page for instructions.
	
	JMP HLRLD	/ Everything from here to HELRLD is data.

DATA,	1077; 7710	/H
	4577; 4145	/E
	0177; 0301	/L
	0177; 0301	/L
	4177; 7741	/O
	4477; 3146	/R
	0177; 0301	/L
	4177; 3641	/D
	7500; 0000	/!

	DATA-1		/ Pointer to our text patterns
	0334 		/ Initial horizontal value
HLRLD,	CLA
	TAD HLRLD-1	/ Load initial horizontal position
	DCA HORIZ	/ and put it in LINC register 1
	TAD HLRLD-2	/ Get our DATA pointer
	DCA HALFCH	/ Put it in the pattern register

PUTCH,  LINC
	1762		/ DSC I 2
	PDP

	/ The DSC instruction pre-increments the bitmap "register"
	TAD I HALFCH	/ Take a look at the value we printed.
	SNA		/ If it's zero,
	JMP HLRLD	/ then we're done.  Refresh!
	CLA		/ Otherwise reset vertical to 0
	JMP PUTCH	/ And display it
$
```

## Sega SG-1000
The Sega SG-1000 is the predecessor the famous Master System and rocks the venerable Zilog Z80 with a TMS9918 VDP. Seatsafetyswitch over on the Discord got fired up about writing some assembly for it and came up with this masterpiece! The assembly could potentially run on a Master System or Genesis if, and I quote, "you're willing to get really weird with it." I'm 100% on-board if someone wants to get "weird" with it and get some Hellorld! on a Genesis!

Code: 

It's actually too long to paste here in its entirety, but check out the [full Assembly file by clicking here!](https://github.com/Nakazoto/CenturionComputer/blob/main/Hellorld/Hellorld_SG1000_Code.asm)

![](https://github.com/Nakazoto/CenturionComputer/blob/main/Hellorld/Hellorld_SG1000_ASM.png)

## TI-83 Plus
Oooh, I'm 100% on board for this one! The TI-83 is really a highly specialized Z80 computer, which means it can do computery things, like print "Hellorld!" Which is exactly what stamasd over on the Discord did. Unfortunately, neither them nor I have the appropriate cable to transfer the program over to our calculators. If someone out there does, shoot me some photos of the program running on the real-deal hardware!

Code:
```
.NOLIST
#define   end   .end
#include "ti83plus.inc"
.LIST
    .org 9D93h
    .db $BB,$6D
    ld a,0
    ld (CURCOL),a
    ld (CURROW),a
    ld hl,text
    bcall(_NewLine) 
    bcall(_NewLine) 
    bcall(_PutS)
    bcall(_NewLine) 
    ret
text:
    .db "Hellorld!",0
.end
end 
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Others/TI-83_Hellorld.png)