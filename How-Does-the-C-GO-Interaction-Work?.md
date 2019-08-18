Before I get too far, I need to understand some details that will affect how I approach the wrapping. Specifically:
* There are two runtime environments. How do they interact?
** As separate threads?
** Not well?
** ??
* Go garbage collection
** does it need explicit support (triggers, etc)?
* ??

Not sure what I'm going to find yet, but I do need a small project to begin playing around in this area.

But first, let's see if we can get the basics working. There is an [examples repo](https://github.com/libp2p/go-libp2p-examples) on the libp2p site. The Host example is basic and straightforward. Can we call it from 'C'? Yes, we can. Here is the host.go file modified to be called from 'C'. The changes are highlighted. Basically, we've imported the C pseudo module, renamed 'main' to 'old main' and exported it. Then added a blank 'main'.

````package main


import "C"

import (
	"context"
	"crypto/rand"
	"fmt"

	"github.com/libp2p/go-libp2p"
	"github.com/libp2p/go-libp2p-crypto"

        
)

//export Old_main
func Old_main() {
	// The context governs the lifetime of the libp2p node
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	// To construct a simple host with all the default settings, just use `New`
	h, err := libp2p.New(ctx)
	if err != nil {
		panic(err)
	}

	fmt.Printf("Hello World, my hosts ID is %s\n", h.ID())

	// If you want more control over the configuration, you can specify some
	// options to the constructor

	// Set your own keypair
	priv, _, err := crypto.GenerateEd25519Key(rand.Reader)
	if err != nil {
		panic(err)
	}

	h2, err := libp2p.New(ctx,
		// Use your own created keypair
		libp2p.Identity(priv),

		// Set your own listen address
		// The config takes an array of addresses, specify as many as you want.
		libp2p.ListenAddrStrings("/ip4/0.0.0.0/tcp/9000"),
	)
	if err != nil {
		panic(err)
	}

	fmt.Printf("Hello World, my second hosts ID is %s\n", h2.ID())
}

func main() {

}
````
The we build the library: go build -o host.so -buildmode=c-shared host.go
This produced host.so and host.h . We then created the C module - top.c:
````#include "host.h"

int main () {
  Old_main ();
}
````
Then we built the executable: gcc -o host top.c ./host.so . When run we got the expected results. Is this significant? Yes. Basically, when we linked the host.so file, we brought the whole Go environment and I'm guessing a significant part of libp2p with us. But let continue.

