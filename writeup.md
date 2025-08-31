# [Just some avocado]

**Category:** [Forensics]  
**Author:** [Shreyas B]  

## 🔎 Description
> just an innocent little avocado!



Initially I tried to invert the image, change contrast, brightness etc.

After realising there was sneaky, I used an exiftool.
Looked around, found nothing.

Then did

``` strings avocado.jpg ```

At the end of the output, there was a string 'justsomezip.zip' and 'staticnoise.wav'

Realising these were embedded files, I used binwalk to extract these files.

The zip file required a password to open, I tried various tools on the original image again but found nothing.

Opened the discord server to find that it was just to be brute forced.

So using rockyou.txt I found the password and opened the zip file.

Password - impassive3428

The zip file 'justsomezip' required a password as well, so following my first instinct which was to put the .wav file in a spectrum analyser, which read a text
d41v3ron
which was the password of the other zip file.

This zip file contained the flag - scriptCTF{1_l0ve_d41_v3r0n}



# [Emoji]

**Category:** [Misc]  
**Author:** [Shreyas B]  

## 🔎 Description
> Emojis everywhere! Is it a joke? Or something is hiding behind it.


## Solution
out.txt contained garbled text, which is what generally happens when one character encoding is misinterpreted as another.

After a bit of trial and error, encoding this text as latin1 and decoding as utf-8 gave a string of mahjong tiles.

After looking around, I saw that there are 48 Mahjong tiles, my first thought was to map these to starting from Uppercase to lowercase alphabets, but I didnt get anything remotely readable.

Mahjong tiles have base 01xF000 (126976), then I thought was to store the string of mahjong tiles as list of numbers, each as the (unicode of character - base).

This list contained numbers between 0 and 255, most of them between 65 and 122 (lowercase and uppercase alphabests), which meant that it was just ascii text, after converting each of these numbers to their corresponding letter in ascii,

I got the flag - 
scriptCTF{3m0j1_3nc0d1ng_1s_w31rd_4nd_fun!1e46d}

# [Mod]

**Category:** [Crypto]

## Solution
(My teammate is the one who submitted this but I didn't realise that and solved it in another way)

The secret number is a random number between 1 and 2^256.

After running the code a few times on my own I saw that the number generated was generally of the order 10^77.

So I figured, if my guess is say, 2*10^77, one of the following will happen:

1. I get a remainder less than 2*10^77.

   This means, if the secret number is actually >10^77, the answer will just be 2*10^77 - remainder.

2. If my remainder is 2*10^77, it means the secret number is greater than 2*10^77.

    Though it will fail in this case, I am bound to eventually get a number which is of the range 10^77< num < 2*10^77 , from which I will get the answer.

By doing this I got the flag, after which I realised, the way to actually do it was by guessing -1.

# [Div-2]

**Category:** [Misc]

## Solution
This was just a simple binary search.

If guess <= secret, we get 0 otherwise we get 1.

So, i kept iterating in the binary search initializing l=2^127 and r = 2^128 till while l<=r.

I then got the flag, scriptCTF{b1n4ry_s34rch_u51ng_d1v1s10n?!!}

# [Enchant]

**Category:** [Misc]

## Solution

This too was a simple conversion from enchantment table language (which I got to know is actually called the Standard Galactic alphabet) to ascii which gave the text

"Minecraftisfun"

So i figured the flag will be scriptCTF{Minecraftisfun}.








