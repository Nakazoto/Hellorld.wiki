![hellorld](https://github.com/user-attachments/assets/bd379079-5d44-43f6-bdb7-25927ae6a971)
![hellorld1](https://github.com/user-attachments/assets/96d48bf6-187f-4a66-be32-f588043199b1)

This is a little thing I have been working on.
I thought it was of suitable madness, and I may be a little late, but here you go anyways.
It consists of:

A TRS-80 model 100 portable computer

An old battery tester

A Realistic CTR-60 cassette recorder

An old bulk tape eraser

A bunch of cassette tapes (new, because they were cheaper than NOS)

An unused PC case as a rudimentary monitor stand and peripheral storage (acoustic couplers!)

An old VGA CRT monitor I picked up at Free Geek Twin Cities for $5

An old black and white 5" CRT TV I picked up at goodwill

A VGA to Composite adapter

Steve Adolph's MVT100 terminal board (with VGA output!)

Steve Adolph's REX# board (internal flash storage, ROM emulation, built-in MVT100 driver)

Hey Birt's Backpack drive

An old bag

A piece of aluminum sheet from Menard's

PAIN (A LOT OF IT)


This Hellorld! program is written in BASIC for now, but I have a memory monitor and may write another one in machine language too if I have time.
But yeah. This is the CIM100BC (Completely Impractical Model 100 Based Computer)
I may hook it up to the internet via an ESP 8266 board, but I don't know.

I may also post other Hellorld! programs here, one on a <FULLY> mechanical computer that I'm working on that uses a Comptometer model C-light from 1911 as the ALU, or on a TI SR-56 programmable calculator with a printer or raspberry pi emulating the printer (that one is from 1976)


The code consists of:


5CLS

10FOR X=1 TO 69

20?TAB(X);"HELLORLD"

30NEXT X

40?TAB(X);"HELLORLD"

50X=X-1: IF X=1 THEN 10

60GOTO40


For context, spaces in model 100 basic aren't always necessary, and ? is a shortcut for PRINT.

Thank you for looking at this entry!