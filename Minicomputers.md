# Hellorld! on Minicomputers
This is a page dedicated to "Hellorld!" running on minicomputers. What exactly classifies a computer as a "minicomputer" is sometimes a little blurry, but in general, we're focusing on large scale systems that aren't quite full on mainframes. Entries are in alphabetical order.

Quick links:
| | | | |
| ------------------ | ------------------ | ------------------ | ------------------ |
| [MERA-400](https://github.com/Nakazoto/Hellorld/wiki/Minicomputers#mera-400) | [PDP-12](https://github.com/Nakazoto/Hellorld/wiki/Minicomputers#pdp-12) | [SEL-810A](https://github.com/Nakazoto/Hellorld/wiki/Minicomputers#sel810a) | |

## MERA-400
The MERA-400 is a 16-bit Polish minicomputer from the mid 70s. See [here](https://mera400.pl/files/mera400-introduction.pdf) for more details and [here](https://mera400.pl/Galeria) for some pictures.

Below is the assembly code for a simple "HELLORLD!" written in ASSM syntax - this is the original MERA-400 assembler:
```
PROG*
 DEV=15/14+3/10.
 OU,2(DEV+16/4)
 C.C.C.
C:
 LW,1(HELLO)
 SLZ,1.
 LWT,2,0.
LOOP:
 LB,2,1.
 CWT,2,0.
 JES,END.
EN:
 OU,2(DEV+24/4)
 ERR.EN.OK.
ERR:
 HLT,1.
OK:
 AWT,1,1.
 UJS,LOOP.
END:
 HLT,0.
HELLO:
 TEXT*0.
 "HELLORLD!".
FINPROG*
```

The same code for a modern [emas](https://github.com/jakubfi/emas) cross-assembler looks like this (a bit more readable and with some comments):
```
        .equ    DEV 15\14 + 3\10        ; terminal is connected to port 3 on I/O channel 15
        ou      r2, DEV + 16\4          ; send "reset" I/O command to the terminal
        .word   c, c, c
c:
        lw      r1, hello               ; load address of "HELLORLD!" string to r1
        slz     r1                      ; shift r1 left (in preparation for byte addressing)
        lwt     r2, 0                   ; clear r2
loop:
        lb      r2, r1                  ; load byte at the address stored in r1 into r2
        cwt     r2, 0                   ; is it 0?
        jes     end                     ; if it is, jump to "end"
en:
        ou      r2, DEV + 24\4          ; send byte stored in r2 to the terminal
        .word   err, en, ok
err:
        hlt     1                       ; if the terminal controller doesn't respond - halt
ok:
        awt     r1, 1                   ; move pointer to the next letter
        ujs     loop                    ; loop over
end:
        hlt     0                       ; halt
hello:
        .asciiz "HELLORLD!"
```

Since I don't have an operating system running on my machine, code has been cross-assembled and its hexdump has been entered manually word by word using the control panel, as shown in the [video](https://www.youtube.com/watch?v=1s19IyPkF2A). Thus the code runs on a "naked machine", as they called it back then. :-)

Finally, this is the result of "HELLORLD!" running on MERA-400 with a MERA 7953N terminal connected:

<img src="https://github.com/Nakazoto/Hellorld/assets/1270167/43d43d9a-84c8-48c4-92a4-b221e62c722c" width="800">

## PDP-12
The story of this one is absolutely epic! The PDP-12 is an interesting combination of the LINC computer and the PDP-8 from 1969. The PDP-12 does have a front panel and a screen, but using that screen is no small feat. SpaceHobo over on the Discord did some pretty amazing work getting "Hellorld!" to run in an emulator, and once confident in the program, handed it off to Dr. Peterson to toggle into a real-deal running and working PDP-12! And here's where things get exciting.

When toggled in, it didn't actually work. SpaveHobo and Dr. Peterson debugged it as best they could, but there was the lingering doubt that maybe something in the real machine wasn't working right. It seems that the the AC never clears after returning from LINC mode: the AC always seems to have 0030 in it. That was weird indeed, and Vince who had been following along (who was the author of the emulator and also happens to have a real deal running and working PDP-12), decided to give the code a shot and got the same exact result! [This sparked a ton of interesting conversation and deep-diving](https://forum.vcfed.org/index.php?threads/pdp-12-435-at-the-university-of-minnesota-duluth.1241469/page-7#post-1346224). 

It turns out, it was a bug in the emulator!

To quote SpaceHobo:

"Incidentally, we found this because my friend sent me a video of him single-stepping through the code on the console in Duluth.  I watched the blinkylights on my phone while having a pint down the pub here in London, and scribbled my diagnosis and (what I first thought was) a workaround on a copy of the listing.
Vince tried it on his 12 in Oregon, and found that both machines behaved the same way.  He had a fix in the emulator shortly after, and confirmed my "workaround" was actually a correct fix."

Y'all, do you know what this means? We're not just printing "Hellorld!" we're doing science stuff over here! This has got to be one of the coolest "Hellorld!" stories on the planet!

[Full code with comments available here](https://zork.net/git/SpaceHobo/hellorld-pdp12).

Code:
```
/ helrld.pa, by Nick Moffitt <nick@zork.net>

	LINC=6141	/ Instruction to switch to LINC mode
	PDP=0002	/ Instruction to switch back to PDP-8 mode

	HORIZ=1		/ LINC register 1, for horizontal position
	HALFCH=2	/ LINC register 2, points to each half of character

	*200		/ Standard starting page for instructions.
	
	JMP HLRLD	/ Initial vector to cleanup at end of block.
			/ AC should be clear at start,
			/ but the only side-effect is a single frame
			/ at the wrong y-value.  It's self-correcting.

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
HLRLD,	TAD HLRLD-1	/ Load initial horizontal position
	DCA HORIZ	/ and put it in LINC register 1
	TAD HLRLD-2	/ Get our DATA pointer
	DCA HALFCH	/ Put it in the pattern register

PUTCH,  LINC
	1762		/ DSC I 2
	PDP
	CLA		/ DSC leaves 0030 in AC

	/ The DSC instruction pre-increments the bitmap "register"
	TAD I HALFCH	/ Take a look at the value we printed.
	SNA		/ If it's zero,
	JMP HLRLD	/ then we're done.  Refresh!
	CLA		/ Otherwise reset vertical to 0
	JMP PUTCH	/ And display it
$
```

![](https://github.com/Nakazoto/Hellorld/blob/main/Minicomputers/PDP12.jpg)

## SEL810A
Aint nothing like getting an oil and gas pipeline mini-computer from the 60s to print "Hellorld!" which is exactly what SomeComputerGuy did, and it's every bit as glorious as it sounds! Not only that, he got it to literally print using an ASR33 teletype as the terminal! The SEL810A is a beautiful "little" minicomputer that's actually built using discrete transistor cards that plug into wire-wrapped backplanes. The machine is surprisingly reliable for creeping up on 70 years old, and it's an absolute work of art inside!

[Here's a video of this very SEL810A running Lunar Lander](https://youtu.be/L743MjJthHY)

Code:

![](https://github.com/Nakazoto/Hellorld/blob/main/Minicomputers/SEL810A_code.png)

![](https://github.com/Nakazoto/Hellorld/blob/main/Minicomputers/SEL810A.jpg)