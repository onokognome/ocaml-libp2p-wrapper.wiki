# Welcome to the Ocaml-libp2p wrapper project

[Libp2p](https://libp2p.io/) is a fairly extensive library that handles most (all?) of the networking tasks need to create p2p applications. I'd like to do some work in this area using Ocaml. So we need a marriage to occur.

## Libp2p - why a wrapper?
The libp2p folks have decided to take a multiple implementation approach where there is a separate implementation of their library for each language. They have extensive documentation but there's not really a language-neutral description with enough detail to start developing from. So one would be forced to read an existing implementation for a lot of details. So why not do a wrapper as a first step? You'd learn the API's and the functionality but not have to re-code everything to get something working.

## Wrapping go-libp2p
The approach I'm going to try is to first wrap the Go in C, then wrap the C in Ocaml. I'm making this choice because there is a pretty good linking structure between Go and C, and also between Ocaml and C. [Medium](https://medium.com/learning-the-go-programming-language/calling-go-functions-from-other-languages-4c7d8bcc69bf) has a good description of the Go/C interface procedure.

I'm going to try to document the process as I go. It may help others that want to use the C wrapper for their own purposes.

## ... and the learning part
In any cross-language problem like this, there are going to be 'impedance mismatches' - thinks that to directly translate between one language and another. I'm looking forward to finding them as this will get me a more in-depth understanding of how Go functions closer to the machine. 

This should be interesting....