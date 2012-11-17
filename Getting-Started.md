There are multiple ways to work with conexp-clj, and we shall describe to most common ones here.

## Command Line Access 

Probably the easiest way to get started with conexp-clj is to use its command line.  For this, get a pre-compiled version of conexp-clj from its [Download Page](https://github.com/exot/conexp-clj/downloads).  Extract the corresponding `zip` file and switch into the newly created directory.  Then run the following command in a shell (where `$` denotes the shell prompt)
    
    $ ./bin/conexp-clj

This will get you a prompt for conexp-clj, much like

    user=>

You can now use all the power of formal concept analysis from conexp-clj.  Adventure Awaits!

## Command Line Access from Source

It is also possible to get command line access for conexp-clj directly from its source.  Getting this to work requires the following three (easy) steps:

1. Get the [source code](http://github.com/exot/conexp-clj) of conexp-clj
2. Get [Leiningen](https://github.com/technomancy/leiningen)
3. Run the following command from the toplevel directory of the source code of conexp-clj

        $ lein repl

   This will give you a command prompt as in the previous case

        user=>

   However, to get the functionality of conexp-clj, you need to tell the program to use the functions of conexp-clj in the following way

        (use 'conexp.main)

## File Based Access

TDB

## Emacs and nrepl

TBD

## Other ways

It is also possible to use conexp-clj's incomplete GUI fragment.  You can start it running the following code in you favourite shell

    $ conexp-clj --gui

But please note that the GUI is not only (inherently) limited in its functionality, but also quite (not so say: really) buggy.