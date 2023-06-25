# How to build

* tested by Debian(bookworm)

## prepare ocaml

- LEO-II requires Bytes module because of commit [dda2dd4e3a4beb6fbe9f8524edb0082e35f9e30d](https://github.com/hangingman/LEO-II/commit/dda2dd4e3a4beb6fbe9f8524edb0082e35f9e30d) 

```shell
$ sudo apt-get install opam
$ opam switch create ocaml-base-compiler.4.02.0
$ eval $(opam env --switch=ocaml-base-compiler.4.02.0)
$ opam install camlp4

$ ocaml -version
The OCaml toplevel, version 4.02.0
$ gcc --version
gcc (Debian 12.2.0-14) 12.2.0
```

## leo2 build

```shell
$ cd /usr/local/src
$ git clone git@github.com:hangingman/LEO-II.git leo2
$ cd /usr/local/src/leo2/src

$ ./configure && make

$ /usr/local/src/leo2/bin/leo --version
LEO-II version v1.7  (compiled on Unix with OCaml-4.02.0)
```

## integrate with eprover

* https://packages.debian.org/source/bookworm/eprover

```list
$ sudo apt-get install eprover
$ vim ~/.leoatprc
e = /usr/bin/eprover
```