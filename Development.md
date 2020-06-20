Instructions and hints on developing Stan. Also contains helpful commands during the project development and testing.

### Generate test HTML report

```shell
$ ./report
```

Open `stan.html`.

### View HIE AST of a file

This is helpful for debugging purposes and for inspecting how HIE files look like.

```shell
$ cabal build all
$ cabal repl lib:stan
ghci> import Stan.Hie.Debug
ghci> readHieFiles ".hie" >>= debugHieFile "target/Target/Partial.hs"
```

### Generate "All inspections" markdown

```
cabal run stan -- inspections-to-md | xclip -i -selection clipboard
```

And then edit the ['All inspections' Wiki page](https://github.com/kowainik/stan/wiki/All-inspections) by pasting the generated markdown:
* <kbd>Ctrl</kbd> + <kbd>p</kbd>

> Note: probably Cabal output can be copied as well, make sure it doesn't go on the page.