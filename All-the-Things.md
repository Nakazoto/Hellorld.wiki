# Hellorld! on All the Things
One of the greatest things about "Hellorld!" is it's really friendly for being displayed on all sorts of interesting displays, even 7-segment LED displays. This page is dedicated to getting all sorts of wild things to show "Hellorld!" Entries are in alphabetical order.

Quick links:
| | | | |
| ------------------ | ------------------ | ------------------ | ------------------ |
| [Multitech MPF-1 (aka Microprofessor)](https://github.com/Nakazoto/Hellorld/wiki/All-the-Things#multitech-mpf-1-aka-microprofessor) | [Multitech MPF-1P (w/ VFD)](https://github.com/Nakazoto/Hellorld/wiki/All-the-Things#multitech-mpf-1p-w-vfd) | [Psion Organiser II LZ](https://github.com/Nakazoto/Hellorld/wiki/All-the-Things#psion-organiser-ii-lz) | [VTech Genius Leader 4000 ](https://github.com/Nakazoto/Hellorld/wiki/All-the-Things#vtech-genius-leader-4000-aka-precomputer) |

## Multitech MPF-1 (aka Microprofessor)
The MPF-1 was introduced in 1981 as a training board to teach the fundamentals of Z80 assembly in schools and colleges. Featuring a Z80-A running at 1.7MHz it supports 158 instructions, programmed as hex using a modest keyboard, and a 6 character 7-segment display to show various parameters about the system. It has a ROM monitor program that runs in the background. Admittedly this code does CALL the screen drawing routine, which reads in 6 bytes from an address starting at the location pointed at by register IX, with each byte broken down into binary coded segment positions.
It uses a nested loop of XTHL (Stack exchange HL-HL') to slow the output to a readable speed. 
HELLORLD! does not fit in 6 characters, so the scroll was deemed necessary.

![MPF-1 in middle of Hellorld](https://github.com/Nakazoto/Hellorld/assets/87023977/56d5c09d-0385-43f3-89a5-11fd4212834e)
[Code](https://github.com/Nakazoto/Hellorld/files/13091212/HELLORLD.for.MPF1.txt)

```
1800	LD IX, &1850	DD 21 4B 18		;Display register text string starts at &184B
1804	LD A, &11	3E 11			;Length of text string
1806	LD &1820, A	32 20 18		;Stick that into scratch memory at &1820

1809	CALL &0624	CD 24 06		;Display what IX points to
180C	CALL &1821	CD 21 18		;CALL the pause loop
180F	LD A, &1820	3A 20 18		;Pull string position pointer in from memory
1812	DEC A		3D			;Decrease text string pointer
1813	LD &1820, A	32 20 18		;Save it in memory
1816	JZ &1800	CA 00 18		;If Text string pointer is zero redo from start
1819	DEC IX		DD 2B			;If not, Decrease register pointer IX
181B	JP &1809	C3 09 18		;Move to next character

181E	NOP		00			;Gap
181F	NOP		00			;Gap
1820	SCRATCH MEMORY	00			;Text string position pointer

1821	LD A, 15	3E 15			;Speed of scroll multiplier- secondary loop (loop multiplier)
1823	LD B, A		47			;Load value into register B
1824	LD A, 20	3E 20			;Speed of scroll loop- primary loop counter value
1826	LD C, A		4F			;Load that value into register C. Loop will operate B*C times. One loop of C is appx 0.1s.

1827	CALL &1832	CD 32 18		;Call the primary loop code to slow the output down.
182A	DEC C		0D			;Decrease multiplier counter one time.
182B	JNZ &182A	C2 2A 18		;Repeat calling the primary loop until multiplier reaches zero.
182E	CALL &0624	CD 24 06		;Call Display routine again because loop code kills screen
1831	RET		C9			;Return

1832	XTHL		E3			;Stack Exchange HL-HL'  (Primary loop starts here)
1833	XTHL		E3			;Stack Exchange HL-HL'
1834	DEC B		05			;Decrease loop counter by one
1835	JNZ &1832	C2 32 18		;Loop until loop counter reaches zero
1838	CALL &0624	CD 24 06		;Call Display routine because XTHL kills screen
183B	RET		C9			;Return

183C	TEXT 		00			;Space
			00			;Space
			00			;Space
			00			;Space
			00			;Space
			00			;Space
			50			;!
			B3			;D
			85			;L
			03			;R
			BD			;O
			85			;L
			85			;L
			8F			;E
			37			;H
184B			00			;Space
			00			;Space
			00			;Space
			00			;Space
			00			;Space
1850			00			;Space
```

The Starts At position is far right memory location minus six empty spaces unless you want the screen to begin with text on. Calculate the number of characters you have and put that in as Length of Text String. 
IX is shifted down through memory locations, which displays the "window" of 6 characters.

![Segment Calculator](https://github.com/Nakazoto/Hellorld/assets/87023977/ab4df320-bc85-42bc-b4e7-6fe5719f1554)

From the Users Guide:- the Text data can be created using this- pick the segments, allocate them a 1 in the bitwise table, calculate the value in hex and insert it in memory for it to display.

## Multitech MPF-1P (w/ VFD)
Normally, I try to avoid duplicate entries on systems, but not only is the code pretty dramatically different, this particular MPF-1 has a gorgeous Vacuum Fluorescent Display! The code does lean on system calls, so it is an interesting contrast to the MPF-1 shown above, which appears to be a bit more bare metal. 

Code:
```
  CALL  CLEAR  | F000: CD B9 09    | Clear Display
  LD HL,TXT    | F003: 21 14 F0    | Load pointer to text data to HL register
  CALL  MSG    | F006: CD CA 09    | Write text at HL pointer until Carriage-Return
  LD IX,DISPBF | F009: DD 21 2C FF | Load pointer to display buffer into IX register
  CALL  SCAN   | F00E: CD 46 02    | Wait for the user to press a key
  JP    PRI_MPF| F011: C3 00 00    | Jump back to the start of the monitor
TXT:           | F014: 48 45 4C 4C | 'HELLORLD!' and a CR in ASCII
  'HELLORLD!\N'| F018: 4F 52 4C 44 | 
               | F01C: 21 0D       | 
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Others/MPF-1P_VFD1.jpg)

![](https://github.com/Nakazoto/Hellorld/blob/main/Others/MPF-1P_VFD2.jpg)

## Psion Organiser II LZ
The Psion Organiser launched in 1984 and was marketed as a full-on pocket computer. The Oragniser 2 shown here was released in 1986 as the successor the Organiser 1. The 2 was rocking an 8-bit Hitachi 6301 family processor, 64kb of battery backed RAM, and datapak support for expansion. The keyboard was “much improved” over the 1 model, but, you know, that still looks daunting. Which is even more impressive that Staven managed to get it to Hellorld! The code is just a string of raw hexadecimal that I have absolutely zero clue what means, but Staven has a Github dedicated to the project with all sorts of wonderful information.

[ Click here for Staven’s Github on this project](https://codeberg.org/Storkman/hellorld-psion2/src/branch/master).

Code:
```
CE0000200A48454C4C4F524C44210086193F14A600084D27043F1020F63F4839
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Others/Psion.jpg)

## VTech Genius Leader 4000 (aka. PreComputer)
The "Genius Leader" is a line of Z80 based learning computers, known in the US as "PreComputer". If an (E)EPROM contains the correct signature, the machine happily executes any Z80 code you throw at it. This "hellorld!" does not use firmware ROM syscalls to display the text, but instead communicates with the LCD controller directly. That's why the code must include the whole HD44780 initialization code.

For the sake of simplicity, the text is written to the middle of the screen, without taking care of the display segmentation. That's why the exclamation mark appears on a different line - it crosses the display RAM segment boundary...

![GL4000_hellorld](https://github.com/Nakazoto/Hellorld/assets/2449367/d2bfff9b-fee3-4ffc-a81e-856be2105846)

[Code](https://github.com/Nakazoto/Hellorld/files/13078259/hellorld_asm.txt):

This code should also work on the GL2000 series (2-line LCD) or even PreComputer 1000 (1-line LCD) if the LCD offset (LCD_SETDDRAMADDR) and autostart signature are altered accordingly.

```
; "Hellorld!" for VTech Genius Leader 4000 Quadro aka. PreComputer
org	08000h

; VTech cartridge header
	.db	#0x55
	.db	#0xaa
	
	; "Normal" signature (i.e. non-autostart program cartridge)
	;.db #0x47 ; "G"
	;.db #0x41 ; "A"
	
	; "Auto-start" signature for PreComputer1000
	;.db #0x33  ; 0x33 = autostart jump to 0x8010
	;.db #0x00  ; Dont care
	
	; "Auto-start" signature for GL2000/4000/6000
	.db	#0x59	; "Y"
	.db	#0x45	; "E"
	
	; End of cartridge header
	di	; Disable interrupts
	ld	sp, #0xdff0	; Load Stack Pointer near top of RAM
	jp main

; LCD support functions
lcd_delay:
	push hl
	ld hl,0010fh	; Delay length
loop_lcd_delay:
	dec l
	jr nz,loop_lcd_delay
	dec h
	jr nz,loop_lcd_delay
	pop hl
	ret
lcd_write_control:
	out (00ah),a	; Write to LCD control register/port
	call lcd_delay	; Delay long...
	call lcd_delay	; ...by delaying twice
	ret
lcd_write_data:
	out (00bh),a	; Write to LCD data register/port
	call lcd_delay	; Delay a bit
	ret
lcd_init:
	; Initialize the HD44780 LCD controller
	
	; Enter 8 bit mode by sending 0x38 four times
	ld a,038h	; 0x38 = Function set: 2 Line, 8-bit, 5x7 dots
	call lcd_write_control
	call lcd_write_control
	call lcd_write_control
	call lcd_write_control
	
	; Clear screen
	ld a,001h
	call lcd_write_control
	
	; Set cursor/insert mode
	ld a,00fh		; LCD_DISPLAYCONTROL | LCD_DISPLAYON | LCD_CURSORON | LCD_BLINKON
	call lcd_write_control
	ld a,006h		; LCD_ENTRYMODESET | LCD_ENTRYLEFT | LCD_ENTRYSHIFTDECREMENT
	call lcd_write_control
	ret

; Main function
main:
	call lcd_init
	
	; Start output at a continuous part of VRAM around the center of the screen
	ld a,0c8h		; LCD_SETDDRAMADDR | 72
	call lcd_write_control
	
	; Start at beginning of string
	ld hl,str_hello
	
	; Print loop
loop_print:
	ld a,(hl)	; Load next char
	or a	; Check if it is zero
	jr z,loop_halt	; If it is: Jump to end of loop
	
	call lcd_write_data
	inc hl
	jr loop_print
	; End of print loop
loop_halt:
	jr loop_halt	; Loop forever

; Data
str_hello:
	.ascii "Hellorld!"
	.db 0x00	; Zero-termination

```
A SDCC based SDK for those machines is available on [HotKey's Github](https://github.com/hotkeymuc/vgldk).