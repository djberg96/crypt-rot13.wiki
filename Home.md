## Description
 
A library for performing simple character rotation (i.e. Caesar Cipher) encryption.

There are many like it, but this one is mine.

## Installation

`gem install crypt-rot13`
   
## Synopsis
```ruby
require 'crypt/rot13' # crypt-rot13 also works

# Rotate characters 3 places
str = Crypt::Rot13.new("Hello World", 3)
puts str # "Khoor Zruog"
```

## Caveats

Not unicode friendly. Only works on ASCII values 65-90 and 97-122. Other characters will effectively be ignored, i.e. remain the same.

See http://en.wikipedia.org/wiki/ROT13 for more on ROT13

## General Notes

I wrote this library back in the early days of Ruby when there weren't yet a lot of libraries out. I mostly did it for kicks, and because Perl had a rot13 library, so I felt Ruby should have one, too.