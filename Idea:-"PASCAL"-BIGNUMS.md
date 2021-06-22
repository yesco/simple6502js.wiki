# PASCAL BIGNUMS

I was kindof impressed by this 21 bytes multiplication routine for 6502; 

Ok, so what's the big deal? Most 8-bit by 8-bit are also about 20 bytes.

Well, this one is kind of "special":

it can do either 8 bits operands (and 16 bit result), 24->48, 32->64 bits!

It got me thinking about a generic bignum library (binary).

The first basic idea was that the building of the result always happened at "here", thus being able to expand dynamically as needed. Then it could either be copied when finished or just alloted! (and later freed possibly).

The first byte would be the count of bytes. So basically it's a PASCAL (string) BIGINT! Lol

Getting excited I started sketching; if I could get "infinite" arithmetic for "free" with so little code...

<pre>
First byte:
00: normal case, bytes = 0, encoding of 0!
01-7F: positive numebers
80: -0 I guess...
81-8F: negative numbers
(maybe replace 7F and 8F by +inf and -inf)
lower 7 bits is the number of bytes.
</pre>

But then I got thinking, I could get "binary decimals" (binaries anyone? LOL) too.

modification:

00: 
01-3F: lower 6 bits is ˜offset" (i.e. number of leading 00s), this sorts correctly w positive integers. This is then followed by a "pascal positive integer", same encoding as "normal"
40-7F: positive integers (lower 6 bits is length in bytes)
80-CF: negative integers, invert bits to get byte length (then sorts correctly)
CF-FF: negative "binaries" (encoding the same as for positive).

Then I started thinking.... When did I ever use a BigNum Last? Oh, like on a lisp where they often come as default, and usage: just calculating fac and fib for fun....

So, it's probably not needed at all. I just thought it would be fun to replace.

This was the code:
<pre>
LDA #$30
       ;      LDX #$67
       ;      STA $61
       ;      STX $6A
       ;      LDY #$09    ;8 bit operation
       ;      JSR CT32X04
       ;      LDA $64
       ;      LDX $65
       ;          ; .. Here,  .X, .A = 16 bit result, .A=80  .X=19
       ;

CT32X04:
        LDX #$09
XMEX01:
        ROR $60,X 
        DEX
        BNE XMEX01
        BCC YMEX01
        LDX #$FC
        CLC
XMEX00:
        LDA $69,X       
        ADC $6E,X       
        STA $69,X       
        INX
        BNE XMEX00
YMEX01:
        DEY
        BNE CT32X04
        RTS       
</pre>

I did look at it and noticed that 8 bit multiplication even if it supposedly do less work was still quite expensive: 1008 cycles or so,  32-bit: 3700 cycles.

Still, it's very short!

http://forum.6502.org/viewtopic.php?f=2&t=5017