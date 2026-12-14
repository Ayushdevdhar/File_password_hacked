### File_password_hacked
In this first I created a password protected file of security level AES256(highest level of protection) this I did using 7- Zip named software. Then I use Linux to open that file and use JTR to crack the password. This is really fascinating experience.

# Why I did?
So, I am a cyber enthusiast, so I want to explore more depth in this field that's why I did this.

# When I did?
For a zip file I did around 2 months ago but for particular this .7z file I'd in last months of 2026.

# What I did?
As I mentioned above, I recovered the password of a `.7z` file using JTR. Believe me, it was quite difficult! The process felt like a stretched string because, for every password guess, the key-derivation process had to perform approximately **524,288 iterations**. So it takes very much time you can see it in screenshots.

## How I did?
First of all don't take it as hacking, this is more like a Lab.I create a file name **secret_file.7z** using *7z* named software. Then I open it in linux 
and install JTR**John the ripper** you can use rainbow also. Then make hash of that encrypted file and match that hashes with wordlist of JTR.

# Personal talk
Although JTR is very fast and your system is also very good but due to the nature of AES256 it takes to much time for guessing the long password especially which are greater than 6 character. And if I say long then in weeks because I have tried for 7 characters long password hash and the speed comes is 600password/sec
and in 15min it completes 0.02% so if speed is constant then also it takes 1250hours approx 7 weeks which is too long . So I will search other faster method in near future very soon.
